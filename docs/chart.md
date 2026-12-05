# OCI Image & Helm Chart Usage

This repository publishes two versioned OCI artifacts to GitHub Container Registry (GHCR) on every semantic release:

- **Container image**: `ghcr.io/joeckr/oci-modified:<version>` (and `:latest`)
- **Helm chart**: `oci://ghcr.io/joeckr/charts/oci-modified` (packaged from [`deploy/helm/`](../deploy/helm/))

Both artifacts are designed to be deployed directly on Kubernetes or consumed as reusable building blocks in downstream `lab-*` repositories.

---

## Direct Helm Installation

Install the published chart directly from GHCR or from a local clone:

```sh
# Install from GHCR OCI registry
helm install oci-modified oci://ghcr.io/joeckr/charts/oci-modified

# Or install from the local checkout
mise run helm-i
# or: helm install test deploy/helm/
```

---

## Consuming as a Subchart in `lab-*` Repositories

To deploy this workload from a downstream `lab-*` repository while keeping environment-specific values, Ingress hosts, and secrets in the lab repo, declare `oci-modified` as a dependency in your lab chart's `deploy/helm/Chart.yaml`:

```yaml
apiVersion: v2
name: lab-my-service
description: Lab deployment using the hardened oci-modified chart
type: application
version: 0.1.0
appVersion: "0.5.1"

dependencies:
  - name: oci-modified
    version: "0.5.1"
    repository: "oci://ghcr.io/joeckr/charts"
```

Run `helm dependency build deploy/helm/` (or `mise run helm-d`), then override values under the `oci-modified:` key in your lab repository's `values.yaml`:

```yaml
oci-modified:
  app:
    env: "lab"
    replicaCount: 1
  ingress:
    enabled: true
    host: "service.lab.example.com"
    className: "nginx"
  pvc:
    storageSize: 2Gi
    storageClass: ""
  secret:
    create: false
    existingSecret: "my-service-secrets"
```

Alternatively, a `lab-*` repository can reference only the hardened OCI image (`ghcr.io/joeckr/oci-modified:<version>`) directly inside its own Helm chart.

---

## Secret Wiring (`secret.create` vs. `secret.existingSecret`)

The chart supports two secret injection patterns via `envFrom` on the Deployment container:

1. **Externally managed secrets (recommended for production / `lab-*` repos)**:
   Leave `secret.create: false` and point `secret.existingSecret` at a Kubernetes `Secret` created externally (for example, by External Secrets Operator or manual `kubectl create secret`):

   ```yaml
   secret:
     create: false
     existingSecret: "oci-modified-external-secret"
   ```

2. **Chart-managed secrets (convenient for local testing)**:
   Set `secret.create: true` with `secret.existingSecret: ""` and provide key-value pairs under `secret.data`. The Deployment automatically annotates pods with a `checksum/secret` hash so updates roll pods automatically:

   ```yaml
   secret:
     create: true
     existingSecret: ""
     data:
       EXAMPLE_KEY: "example-value"
   ```

---

## Key Configuration Values

See [`deploy/helm/values.yaml`](../deploy/helm/values.yaml) for the complete list of defaults:

| Value | Default | Description |
|---|---|---|
| `app.image` | `ghcr.io/joeckr/oci-modified` | Container image repository |
| `app.tag` | `""` (defaults to `.Chart.AppVersion`) | Image tag override |
| `app.port` | `8080` | Unprivileged container listening port |
| `app.env` | `"dev"` | `ENV` environment variable passed to the container |
| `app.resources.limits` | `250m` CPU / `256Mi` memory | Container resource limits |
| `app.securityContext.readOnlyRootFilesystem` | `true` | Enforces read-only root filesystem (writable `emptyDir` mounted at `/tmp` and `/var/cache/nginx`) |
| `app.podSecurityContext.fsGroup` | `1031` | Ensures mounted volumes (PVC, `emptyDir`) are writable by the non-root user |
| `pvc.name` | `template-pvc` | PersistentVolumeClaim name mounted at `/tmp/data` |
| `pvc.storageSize` | `1Gi` | Requested persistent volume size |
| `pvc.storageClass` | `""` | CSI StorageClass name (empty uses cluster default) |
| `configMap.name` | `template-config` | ConfigMap name mounted into `/app/<configMap.file>` |
| `configMap.file` | `template.txt` | File under `deploy/helm/config/` mounted via `subPath` |
| `service.name` | `template-service` | Kubernetes Service name |
| `service.type` | `NodePort` | Kubernetes Service type (`ClusterIP`, `NodePort`, etc.) |
| `service.port` | `8080` | Service port forwarding to `app.port` |
| `ingress.enabled` | `true` | Toggle `networking.k8s.io/v1` Ingress creation |
| `ingress.host` | `"test.joeckr.dev"` | Hostname for Ingress routing |
| `ingress.className` | `"nginx"` | IngressClass name (e.g., `nginx`, `traefik`, `cilium`) |
| `secret.create` | `false` | Create a chart-managed `Opaque` Secret from `secret.data` |
| `secret.existingSecret` | `""` | Name of a pre-existing Secret to inject via `envFrom` |
