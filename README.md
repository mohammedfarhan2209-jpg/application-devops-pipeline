# DevOps Hub deployment configuration

This repository owns the Kubernetes, Helm, and Argo CD configuration for the separate [application repository](https://github.com/mohammedfarhan2209-jpg/application). Application source and static assets are maintained only in that repository.

## Layout

- `helm/go-web-app-chart`: reusable chart with constrained resources, probes, and non-root security settings.
- `gitops/argocd/application.yaml`: declarative Argo CD Application watching this repository's `main` branch.
- `k8s/manifests`: equivalent plain Kubernetes manifests for learning and manual validation.
- `CLOUD-SETUP.md`: cost-checked OCI Always Free + K3s candidate architecture and setup/cleanup notes.

The GitHub Actions workflow in the application repository changes only the Helm image tag in this repository. Deployment-only changes here do not trigger application image builds.

## First setup

1. Set the Helm image repository to `<your-dockerhub-username>/devops-hub`.
2. Confirm the OCI account and region meet the Always Free constraints in `CLOUD-SETUP.md` before creating resources.
3. Install Argo CD in a cluster, then apply `gitops/argocd/application.yaml`.
4. Configure a real DNS hostname and HTTPS before enabling the chart ingress.

See [README-DevOps.md](README-DevOps.md) for CI/CD setup, secrets, reusable deployment steps, troubleshooting, rollback, and project explanation. The Apache-2.0 license and upstream notices are retained.


