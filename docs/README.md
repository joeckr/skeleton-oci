# Documentation

Detailed documentation for this OCI image and Helm chart skeleton lives in this directory, keeping the root [`README.md`](../README.md) focused on a high-level overview and quick start.

## Contents

- [OCI Image & Helm Chart Usage](chart.md) — Consuming the published GHCR image and Helm chart (`deploy/helm/`) directly or as a subchart in `lab-*` repositories, secret wiring (`existingSecret`), and key configuration values.
- [Security & Hardened Architecture](security.md) — Rootless Dockerfile architecture, arbitrary UID / GID 0 permissions, Kubernetes Pod Security Standards (`restricted`) compliance matrix, and hardened Podman setup.
- [Testing & Validation](testing.md) — End-to-end validation across upstream baseline comparison, local Compose, Podman Play Kube, live Kubernetes clusters, and Trivy image/config scanning.
