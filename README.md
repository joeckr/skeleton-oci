# skeleton-oci

A starter skeleton repository for taking prebuilt, open-source container images and hardening them for rootless builds, arbitrary non-root UIDs, and Kubernetes Pod Security Standards (`restricted`), packaged with an accompanying **Helm chart**.

---

## Features

- **Rootless & Hardened Image (`Dockerfile`)**:
  - Builds cleanly in unprivileged, rootless builders (Podman, Buildah, Kaniko/Tekton) without host root or privileged daemon sockets.
  - Runs as non-root (`USER 1031`) with GID 0 group permissions (`chgrp -R 0` / `chmod -R g+rwX`) for arbitrary UID compatibility, listening on unprivileged port `8080`.
  - Ships with an NGINX reference implementation (`nginx.conf`, `default.conf`, `entrypoint.sh`) ready to adapt to any upstream image.
- **Hardened Helm Chart (`deploy/helm/`)**:
  - Ready-to-use Kubernetes chart enforcing PSS `restricted` defaults (`runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `RuntimeDefault` seccomp, `automountServiceAccountToken: false`).
  - Supports standard Kubernetes `Ingress` (`networking.k8s.io/v1`), CSI `PersistentVolumeClaim`, `ConfigMap` mounts, and chart-managed or external `Secret` wiring (`existingSecret`).
- **Local Compose & Baseline Comparison (`compose.yml`, `compose.upstream.yml`)**:
  - Compare unmodified upstream image behavior against the hardened local build before validating manifests with `podman play kube` and live Kubernetes clusters.
- **Structured Documentation (`docs/`)**:
  - Dedicated documentation directory covering Helm/OCI consumption, hardened security standards, and multi-tier testing outside the root README.
- **Environment & Tooling (`mise` & `hk`)**:
  - `mise.toml`: Tool version management (`helm`, `trivy`, `hadolint`, `betterleaks`, `addlicense`, `actionlint`, `shellcheck`, `zizmor`, `hk`, `pkl`, `tombi`, `yamllint`) and task aliases.
  - `hk.pkl`: Git hooks and checks enforcing Conventional Commits, branch protection, secret scanning (`betterleaks`), Dockerfile linting (`hadolint`), Helm linting, IaC misconfiguration scanning (`trivy config`), workflow linting (`actionlint`), security audits (`zizmor`), YAML/TOML linting, shell checking (`shellcheck`), and license checks.
- **GitHub Actions CI (`.github/workflows/`)**:
  - Reusable workflows powered by [`joeckr/ci-templates`](https://github.com/joeckr/ci-templates) (`v1.25.0`):
    - `lint.yml`: Lints GitHub Actions workflows (`actionlint`), Conventional Commits (`commitlint`), Dockerfiles (`hadolint`), and shell scripts (`shellcheck`).
    - `security.yml`: Scans commits and PRs for secret leaks (`betterleaks`), generates SBOMs (`sbom`), scans filesystem vulnerabilities (`trivy-fs`), scans `deploy/` IaC misconfigurations (`trivy-config`), and audits workflows (`zizmor`).
    - `trivy-image.yml`: Scheduled weekly CVE scans against the published GHCR container image.
    - `release.yml`: Automated Semantic Versioning, `deploy/helm/Chart.yaml` version syncing, multi-arch OCI image builds with attestations, and publishing both the image and Helm chart to GHCR.
    - `test_release.yml`: PR dry-run preview for Semantic Versioning, OCI image builds, and Helm chart packaging.
    - `cleanup-ghcr.yml` & `dependabot-auto-merge.yml`: Scheduled GHCR package retention cleanup and automated Dependabot merges.

---

## Documentation

Extended guides live under [`docs/`](docs/README.md):

- [OCI Image & Helm Chart Usage](docs/chart.md) — Direct Helm installs, `Chart.yaml` subchart consumption in `lab-*` repos, `existingSecret` wiring, and key values.
- [Security & Hardened Architecture](docs/security.md) — Rootless Dockerfile architecture, arbitrary UID / GID 0, Kubernetes PSS `restricted` compliance matrix, and hardened Podman setup.
- [Testing & Validation](docs/testing.md) — 4-tier validation workflow (`compose.upstream.yml`, `compose.yml`, `podman play kube`, live K8s `helm install`) and Trivy scans.

---

## Directory Structure

```text
.
├── .github/
│   ├── dependabot.yml
│   └── workflows/
│       ├── cleanup-ghcr.yml         # Scheduled GHCR untagged image cleanup
│       ├── dependabot-auto-merge.yml
│       ├── lint.yml                 # Lints workflows, commits, Dockerfile, and shell scripts
│       ├── release.yml              # Semantic release, OCI build, and Helm chart push to GHCR
│       ├── security.yml             # Secret, SBOM, Trivy FS/config, and zizmor audits
│       ├── test_release.yml         # PR dry-run test for releases, image build, and chart packaging
│       └── trivy-image.yml          # Scheduled CVE scan of published GHCR image
├── deploy/
│   └── helm/
│       ├── Chart.yaml               # Helm chart definition
│       ├── values.yaml              # Default configuration values (PSS restricted)
│       ├── .helmignore              # Ignore rules for chart packaging
│       ├── config/                  # ConfigMap source files (template.txt)
│       └── templates/               # Kubernetes manifests (Deployment, Service, Ingress, PVC, ConfigMap, Secret)
├── docs/
│   ├── README.md                    # Documentation index
│   ├── chart.md                     # OCI image & Helm chart usage guide
│   ├── security.md                  # Hardened container & Podman security guide
│   └── testing.md                   # Validation tiers and Trivy scanning
├── Dockerfile                       # Rootless, non-root NGINX reference image
├── entrypoint.sh                    # Non-root container entrypoint script
├── nginx.conf                       # Hardened NGINX main configuration
├── default.conf                     # Unprivileged port 8080 server block
├── template.txt                     # Local sample file mounted in compose.yml
├── compose.yml                      # Local validation of modified image
├── compose.upstream.yml             # Baseline comparison against upstream image
├── hk.pkl                           # hk git hooks and checks configuration
├── mise.toml                        # Mise tools and tasks
└── README.md
```

---

## Quick Start & Tasks

### Setup

```bash
# Install tools, git hooks, and repository settings
mise run install
```

### Available Tasks

Run tasks with `mise run <task>`:

| Task | Description | Command |
|---|---|---|
| `install` | Install tools, set up git hooks, and apply GitHub repo settings | `hk install --mise` (depends on `repo-settings`) |
| `repo-settings` | Enable delete-branch-on-merge, security alerts, and branch ruleset via `gh` | `gh repo edit ...` |
| `hk` (or `check`) | Run all linters and hook checks | `hk check --all` |
| `build` | Build local test container image for `linux/amd64` | `podman buildx build --platform linux/amd64 -t ghcr.io/joeckr/oci-modified:test . --load` |
| `compose` | Build and start local container stack with Podman Compose | `podman compose up -d --build` |
| `down` | Stop local Podman Compose stack | `podman compose down` |
| `logs` | View Podman Compose logs | `podman compose logs -f` |
| `play` | Test Helm chart manifests locally with Podman Play Kube | `podman play kube rendered.yaml --publish-all` |
| `play-d` | Stop and remove Podman Play Kube pods | `podman play kube rendered.yaml --down` |
| `helm-d` | Build Helm chart dependencies | `helm dependency build deploy/helm/` |
| `helm-l` | Lint Helm chart | `helm lint deploy/helm/` |
| `helm-t` | Render Helm chart templates to `rendered.yaml` | `helm template test deploy/helm/ > rendered.yaml` |
| `helm-i` | Install Helm chart to current Kubernetes cluster | `helm install test deploy/helm/` |
| `helm-u` | Uninstall Helm chart release from cluster | `helm uninstall test` |
| `trivy-config` | Scan `deploy/` for IaC misconfigurations | `trivy config --severity CRITICAL,HIGH --exit-code 1 deploy` |
| `trivy-fs` | Scan repository filesystem for security vulnerabilities | `trivy fs .` |
| `trivy-i` | Build and scan local container image with Trivy | `trivy image ghcr.io/joeckr/oci-modified:test` |

---

## Conventional Commits & Releases

Commits must follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

- `feat: add new feature` -> Triggers a **minor** release (e.g., `v0.1.0` -> `v0.2.0`).
- `fix: resolve issue` -> Triggers a **patch** release (e.g., `v0.1.0` -> `v0.1.1`).
- `feat!: breaking change` -> Triggers a **major** release.
- `chore:`, `docs:`, `ci:`, `test:`, `refactor:` -> Maintenance changes (no release bump).

Upon merging to `main`, `release.yml` automatically computes the next version, updates `version` and `appVersion` in `deploy/helm/Chart.yaml`, creates a Git tag and GitHub Release, and validates the multi-architecture OCI image build and Helm chart packaging.

> [!IMPORTANT]
> **Dry-Run Enabled by Default in Skeleton**: In [`.github/workflows/release.yml`](.github/workflows/release.yml), both the `build` (OCI image) and `helm` jobs default to `dry-run: true` so placeholder skeleton artifacts are not published to GHCR. Once you have created a real project from this template and are ready to build and release, remove `dry-run: true` from `build` (and from `helm` if you want the chart published to GHCR; leave `dry-run: true` on `helm` if the chart is reference-only).

## Support

If you find this project useful, consider supporting my work on [Ko-fi](https://ko-fi.com/joeckr):

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/joeckr)

## License

Licensed under the Apache License, Version 2.0. Please refer to the [LICENSE](LICENSE) file for details. This license applies to the repository files (Dockerfiles, scripts, configurations, and Helm charts); upstream software packaged inside the container image retains its respective license (documented in the published SBOM).
