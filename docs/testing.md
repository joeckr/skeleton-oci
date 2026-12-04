# Testing & Validation Process

This repository defines a multi-tier testing process to validate container security, manifest generation, and runtime compatibility from local development through to production cluster deployment, alongside automated Trivy vulnerability and misconfiguration scanning.

```text
┌─────────────────────────┐     ┌─────────────────────────┐     ┌─────────────────────────┐     ┌─────────────────────────┐
│ Tier 1: Upstream Test   │ ──> │ Tier 2: Modified Test   │ ──> │ Tier 3: Podman Play     │ ──> │ Tier 4: K8s Cluster     │
│ Surface root & cap gaps │     │ Verify non-root & fixes │     │ Validate K8s manifests  │     │ Live Helm verification  │
│ (compose.upstream.yml)  │     │ (compose.yml)           │     │ (podman play kube)      │     │ (helm install)          │
└─────────────────────────┘     └─────────────────────────┘     └─────────────────────────┘     └─────────────────────────┘
```

---

## Tier 1: Upstream Baseline Comparison (`compose.upstream.yml`)

The [`compose.upstream.yml`](../compose.upstream.yml) configuration runs the original, unmodified upstream container image (`nginx:1.31.5-alpine`):

```sh
# Start upstream container
podman compose -f compose.upstream.yml up -d

# Stop upstream container
podman compose -f compose.upstream.yml down
```

**Why test upstream?**
Running the unmodified image against a restricted Podman environment simulates deploying standard public images directly into hardened Kubernetes environments. This surfaces common failures:

- Processes attempting to run as `root` (UID 0) or create/access files without appropriate group permissions.
- Inability to write to system or cache directories (such as `/var/cache/nginx`).
- Failure to bind privileged ports (< 1024) due to dropped capabilities.

---

## Tier 2: Modified Image Local Validation (`compose.yml`)

The [`compose.yml`](../compose.yml) configuration builds and runs the customized [`Dockerfile`](../Dockerfile) containing the adaptations required for rootless, hardened container execution:

```sh
# Build and start the modified compliant container
mise run compose
# or: podman compose up -d --build

# View container logs
mise run logs
# or: podman compose logs -f

# Verify connectivity
curl http://localhost:8080

# Stop modified stack
mise run down
# or: podman compose down
```

**What this verifies:**
- Rootless image build and layer assembly without host root privileges.
- Non-root user execution (`USER 1031`).
- Root group ownership (`chgrp -R 0`) and group read/write permissions (`chmod -R g+rwX`) on runtime paths (`/tmp/nginx`, `/var/cache/nginx`, `/app`).
- Unprivileged port binding (`8080`).
- The [`entrypoint.sh`](../entrypoint.sh) script dynamically handling runtime configuration and mounted files under non-root UIDs.

---

## Tier 3: Local Kubernetes Manifest Testing (`mise run play`)

Before deploying to an actual Kubernetes cluster, test the rendered Kubernetes manifests locally using Podman's built-in `play kube` feature:

```sh
# Render templates and play Kubernetes manifests locally
mise run play

# Teardown the played pod and resources
mise run play-d
```

**How `mise run play` works:**
1. Triggers the dependent task `mise run helm-t`, which executes:
   ```sh
   helm dependency build deploy/helm/
   helm template test deploy/helm/ > rendered.yaml
   ```
2. Executes `podman play kube rendered.yaml --publish-all`, which:
   - Reads the multi-document Kubernetes YAML (`ConfigMap`, `PersistentVolumeClaim`, `Service`, `Deployment`, `Ingress`).
   - Creates a local Podman pod matching the Kubernetes `Deployment` specification.
   - Applies the pod's `securityContext` (`runAsNonRoot: true`, `readOnlyRootFilesystem: true`, capabilities drop, seccomp profile).
   - Mounts the `emptyDir` volumes (`/tmp`, `/var/cache/nginx`), `ConfigMap` (`template.txt`), and PVC (`/tmp/data`) into the container.
   - Exposes container port `8080`.

**Inspecting the local play deployment:**
```sh
# View running pods created by play kube
podman pod ps

# View container status within the pod
podman ps --filter "pod=oci-modified"

# Verify the service responds
curl http://localhost:8080

# Check container logs within the pod
podman logs -f oci-modified-pod-oci-modified
```

**Teardown:**
```sh
mise run play-d
# or: podman play kube rendered.yaml --down
```

---

## Tier 4: Cluster Deployment & Testing on Kubernetes (`mise run helm-i`)

The final phase validates the workload on a live Kubernetes cluster, testing real-world Pod Security Admission (PSA) enforcement, CSI storage provisioning, network policies, and Ingress routing.

### 1. Cluster Prerequisites & Configuration

Ensure your `kubectl` context points to your Kubernetes cluster:
```sh
kubectl config current-context
```

Ensure the container image is accessible to your cluster nodes (e.g., built and pushed to GitHub Container Registry `ghcr.io` or your local registry):
```sh
# Build image locally with target tag
mise run build
```

Configure [`deploy/helm/values.yaml`](../deploy/helm/values.yaml):
- **Ingress**: Configure standard Kubernetes `networking.k8s.io/v1` `Ingress`:
  ```yaml
  ingress:
    enabled: true
    name: template-ingress
    host: "test.yourdomain.com"
    className: "nginx"             # e.g., "nginx", "traefik", or "cilium"
    path: /
    pathType: "Prefix"
  ```
- **StorageClass**: If your cluster uses a specific CSI storage provisioner (e.g., `local-path`, `mayastor`, `ceph-block`), configure `pvc.storageClass` in `values.yaml` or leave it empty `""` to use the cluster's default StorageClass.
- **Security Context & `fsGroup`**: Under `app.podSecurityContext`, `fsGroup: 1031` ensures mounted volumes are writable by the non-root container user in hardened Kubernetes environments.

### 2. Linting & Template Validation

```sh
# Lint the chart for syntax and formatting errors
mise run helm-l

# Inspect the rendered manifests before installation
mise run helm-t
cat rendered.yaml
```

### 3. Deploying to the Cluster

Install the Helm chart release:
```sh
mise run helm-i
# or: helm install test deploy/helm/
```

### 4. Verifying PSS Compliance & Health

Check the pod status and verify that Kubernetes Pod Security Admission (PSA) allowed the pod to run:

```sh
# Check pod deployment status
kubectl get pods -l app=oci-modified

# Inspect pod details and events for security policy rejections
kubectl describe pod -l app=oci-modified
```

> [!TIP]
> If your namespace enforces the `restricted` Pod Security Standard and there are non-compliant settings (such as missing `runAsNonRoot` or un-dropped capabilities), `kubectl describe pod` will show warning events from the `pod-security` admission controller.

Check the application logs:
```sh
kubectl logs -l app=oci-modified -f
```

Verify that the `ConfigMap` file and persistent storage mounted properly inside the pod:
```sh
kubectl exec -it deployment/oci-modified -- cat /app/template.txt
kubectl exec -it deployment/oci-modified -- ls -la /tmp/data
```

Verify network access via port-forwarding:
```sh
kubectl port-forward svc/template-service 8080:8080
# In another terminal:
curl http://localhost:8080
```

### 5. Uninstalling from the Cluster

When testing is complete, clean up the release:
```sh
mise run helm-u
# or: helm uninstall test
```

---

## Security & Image Scanning

Run Trivy scans locally before opening a pull request:

```sh
# Build the local test image and scan it for CVEs
mise run trivy-i

# Scan deploy/ manifests for IaC/Kubernetes misconfigurations (CRITICAL/HIGH)
mise run trivy-config

# Scan the repository filesystem for vulnerabilities and secrets
mise run trivy-fs

# Run all pre-commit linters and security hooks
mise run hk
```
