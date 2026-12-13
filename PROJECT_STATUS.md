# Project status

Last updated: 2026-12-13

## Milestones

| Milestone | Status | Evidence / blocker |
| --- | --- | --- |
| Audit both repositories and tools | Complete | App repo was clean at start; DevOps repo had pre-existing modified `go.mod` (`module` already points at the application repo). `go`, Docker CLI, kubectl and git available. OCI CLI, Terraform, GitHub CLI, Minikube and Argo CD CLIs were absent. Helm 4.3.3 was downloaded to a temporary folder only for chart validation. |
| App routes, probes, Go tests/build | Complete locally | `go test ./...`, `go vet ./...`, native build, and Linux/ARM64 cross-build succeeded. The built binary returned HTTP 200 on all four pages and both probes. Go emitted a non-fatal warning because the global module cache is not writable. |
| Dockerfile and local container verification | Complete locally | Final AMD64 image `devops-hub:audit-final-amd64-20261213` built (3,630,879 bytes, `nonroot:nonroot`). Final Dockerfile built for both AMD64 and ARM64 into a temporary OCI multi-arch archive. A disposable AMD64 container returned HTTP 200 on all four pages and both probes, then was stopped and auto-removed. Distroless runtime has no shell. Existing `clearcall-*` containers/images were inspected and left untouched. The first Docker build found and fixed a missing static asset copy. Apache `LICENSE` is included in the image. |
| Repository separation | Complete locally | Removed duplicated tracked app source, Dockerfile and static assets from the DevOps working tree; retained LICENSE and the pre-existing modified `go.mod` to avoid discarding the user's edit. App source/config changes are committed locally in application commit `9ef5d0d`; push approval is pending. |
| CI/CD and immutable image publishing | Running on GitHub | Application commit `9ef5d0d` is pushed to `main`. GitHub Actions run `49111184744` for “Build, scan, publish, and update GitOps” is currently `in_progress`; publication and cross-repo update are not yet verified. Requires Docker Hub username variable, Docker Hub token, and fine-grained GitHub PAT in application repo settings. |
| Kubernetes / Helm / Argo CD | Locally validated, not deployed | Helm 4.3.3 `lint` passed (one optional icon recommendation) and template rendered expected workload/image/probes. The chart, manifests, and restricted AppProject/Application are ready for the DevOps repository's local commit. No cluster or Argo CD CLI is available. |
| Free cloud and public endpoint | Blocked pending approval/account | OCI Always Free + K3s candidate documented. No OCI account/region/capacity or DNS details available. No resources created and no service exposed. Requires explicit approval before provisioning. |
| End-to-end validation and final cost | Pending | Cannot verify GitHub Actions, Docker Hub publication, cluster, Argo CD sync, public URL, or incurred cost until credentials/account and approval-gated infrastructure exist. |

## Current cost

No cloud resource has been provisioned by this work. Infrastructure cost incurred by this work: ₹0. Future OCI candidate remains ₹0 only within current Always Free quotas and subject to account/region eligibility and capacity; see `CLOUD-SETUP.md`.

## Decisions

- Application source remains in `mohammedfarhan2209-jpg/application`; deployment remains in `mohammedfarhan2209-jpg/application-devops-pipeline`.
- Candidate cloud target is one 2 OCPU / 12 GB A1 VM running K3s, with the VM's public IP and bundled Traefik. This consumes the published free A1 quota. No load balancer, NAT gateway, or managed Kubernetes control plane is required.
- Image tags use the full source commit SHA; secrets are not committed.
- Apache-2.0 license is retained in both repositories.

## Local commits and publication approvals

- Application repository: `9ef5d0d` (`feat: add health probes and container CI pipeline`) pushed successfully to `main`; local branch matches `origin/main`.
- DevOps repository: `bff4d36` (`feat: add free-tier Kubernetes GitOps deployment`) committed locally; the pre-existing `go.mod` edit is excluded and remains uncommitted. Push approval is pending.
- GitHub Actions run `49111184744` is still in progress as of the latest API check.
