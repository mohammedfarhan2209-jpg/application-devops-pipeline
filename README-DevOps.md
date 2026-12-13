# DevOps Hub: reusable delivery pipeline

## Architecture

```text
Application repository (Go + UI)
  └─ GitHub Actions: test, vet, vulnerability scan, multi-arch container build
       └─ Docker Hub: immutable <commit-sha> tag
            └─ automation updates Helm values in this DevOps repository
                 └─ Argo CD reconciles Helm chart into Kubernetes
                      └─ Traefik ingress serves the application
```

The application repository is the sole source for application code. This repository owns deployment configuration. A change here does not run the application's build workflow, which prevents deployment-only CI loops.

## GitHub Actions setup

In the **application** GitHub repository, configure:

| Setting | Name | Value |
| --- | --- | --- |
| Repository variable | `DOCKERHUB_USERNAME` | Your Docker Hub account username |
| Repository secret | `DOCKERHUB_TOKEN` | Docker Hub access token with write access to the `devops-hub` repository |
| Repository secret | `GITOPS_REPO_TOKEN` | Fine-grained GitHub PAT scoped only to `application-devops-pipeline`, with Contents read/write |

Create tokens directly in Docker Hub and GitHub. Never paste token values into chat or commit them. The image is tagged with the full application commit SHA and built for `linux/amd64` and `linux/arm64`. Pull requests run validation without publishing. A push to `main` publishes only after validation and image scanning pass, then makes a bot commit to `helm/go-web-app-chart/values.yaml`.

Set the Helm image repository to `<DOCKERHUB_USERNAME>/devops-hub` once you choose the account. Do not enable ingress until a real DNS name and HTTPS issuer are configured.

Create a public Docker Hub repository named `devops-hub` so Kubernetes can pull images without a registry secret. Apply `gitops/argocd/project.yaml` before `gitops/argocd/application.yaml`.

## New application reuse

To deploy a different application, create a chart under `helm/` or set this chart's image, port, probes, resources, labels, and ingress values for the new workload. Add a separate Argo CD Application pointing at that chart. Keep application CI in its own source repository, publish immutable tags, and grant its workflow write access only to the deployment repository. Avoid sharing application source between repositories.

## Operations

- Check rollout: `kubectl -n devops-hub rollout status deployment/devops-hub`
- Inspect app: `kubectl -n devops-hub get pods,svc,ingress`
- Inspect GitOps: `argocd app get devops-hub`
- Roll back: revert the image tag update commit in Git; Argo CD restores the previous desired image. `kubectl rollout undo` is temporary because GitOps will reconcile back to Git.
- Public cloud candidate, cost controls, HTTPS and cleanup: [CLOUD-SETUP.md](CLOUD-SETUP.md).

## Troubleshooting

- `ImagePullBackOff`: confirm the Docker Hub repository is public, the tag exists, and Helm has the correct username, repository, and tag.
- Probe failures: inspect `kubectl -n devops-hub logs deployment/devops-hub` and check `/healthz` and `/readyz` through a port-forward.
- Ingress returns 404: confirm DNS points to the VM, OCI permits 80/443, chart ingress is enabled, and its class is `traefik`.
- Argo CD reports `OutOfSync`: inspect `argocd app diff devops-hub`; verify repo URL, branch, chart path, and Helm output.
- GitHub workflow cannot push a tag update: check that the fine-grained PAT grants Contents read/write on only the DevOps repo and that branch rules permit the bot.
- OCI reports insufficient capacity: do not choose a paid shape. Retry later in an eligible home-region availability domain if available.

## Attribution and license

This project builds on the upstream Apache-2.0 Go web application and DevOps examples by Mohammed Farhan and the original maintainers credited in the repository history. The Apache License is retained. The UI, current routes and license notices remain in the application repository. Deployment material was adapted for this project's two-repository layout and free-tier constraints.

## Interview walkthrough

Explain the separation of concerns: an app commit runs tests and static checks, then publishes an immutable multi-architecture image; a narrowly scoped token updates a separate deployment repository; Argo CD sees that Git change and reconciles the Helm release; Kubernetes probes and resource/security settings control the running workload. The GitOps commit is the audit trail and the rollback point.
