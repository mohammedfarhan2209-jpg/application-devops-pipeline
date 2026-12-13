# Free cloud deployment candidate: OCI Always Free + K3s

## Architecture and cost guardrails

Candidate: one OCI Ampere A1 VM in the tenancy home region (2 OCPUs, 12 GB RAM, 50 GB boot volume), K3s with its bundled Traefik ingress, Argo CD, and the app. This uses the full published Always Free A1 allocation; it leaves no A1 allowance for another VM. The VM's ephemeral public IPv4 address serves HTTP/HTTPS directly through Traefik, so there is no cloud load balancer or NAT gateway. The A1 allocation is shared across all A1 instances in the tenancy. These limits must be checked in the console before creation; select only resources explicitly marked Always Free.

| Resource | Candidate monthly charge | Free-tier limit / condition |
| --- | ---: | --- |
| 1 x A1 VM, 2 OCPUs + 12 GB RAM | ₹0 | A1 Always Free pool is 1,500 OCPU hours and 9,000 GB hours/month (2 OCPUs + 12 GB); home region and capacity apply |
| VM boot volume, 50 GB | ₹0 | 200 GB total boot + block volume in home region |
| Public IPv4 attached to VM | ₹0 | Oracle states it does not charge for ephemeral or reserved public IP addresses |
| VCN, subnet, internet gateway, route/security rules | ₹0 | VCN resources included; no NAT gateway is planned |
| K3s, Traefik, Argo CD | ₹0 OCI service fee | Runs on the VM and consumes its free compute allowance |
| Outbound transfer | ₹0 within allowance | 10 TB/month Always Free allowance |
| DNS name | ₹0 if using a free DNS provider | User-owned domain can have a separate registrar charge |
| TLS certificate | ₹0 | Let's Encrypt certificate; requires a DNS name and public HTTP/HTTPS reachability |

The budget is ₹0 only while every resource remains within the tenancy's Always Free quota. OCI Free Tier availability depends on region, eligibility, account status and host capacity. The free tier requires a valid payment card for identity verification, and Oracle may place a temporary authorization hold. Never change the account to Pay As You Go or select paid resources as a workaround. This single-node cluster has no high availability and its maximum free A1 compute allocation is shared by K3s, Argo CD, Traefik, the application and the operating system, so set and monitor small requests/limits.

Oracle's current service price list identifies an OKE Basic control plane as free. OKE managed nodes can use A1, and OCI documents Arm worker node support. That is technically viable, but the K3s single-node route avoids a managed cluster's extra networking and load-balancer setup. Neither choice has been provisioned or verified in this account.

## Before provisioning

1. Create or sign in to one OCI Free Tier account; select the home region with A1 capacity.
2. In **Governance & Administration → Limits, Quotas and Usage**, check A1 OCPU, memory, boot volume, VCN and public IP limits.
3. In the resource creation form, verify the A1 shape and 50 GB boot volume show **Always Free eligible**. Do not create if the UI indicates a charge.
4. Confirm that an ephemeral public IPv4 is available for the VM. Use firewall rules to allow inbound TCP 80/443 and restricted SSH from your current IP only. Do not open Kubernetes API port 6443 to the internet.
5. Provide a DNS A record for the VM public IP before requesting a certificate.

Provisioning is intentionally paused until the owner explicitly approves it and confirms their OCI account/region and DNS name.

## K3s bootstrap outline

Run these commands on a fresh Ubuntu ARM64 VM after approval. Use SSH keys, keep SSH ingress limited to your IP, and apply OS security updates first.

```bash
curl -sfL https://get.k3s.io | sh -
sudo kubectl get nodes -o wide
```

K3s' bundled Traefik and ServiceLB remain enabled; ServiceLB binds ports 80/443 on the node. Copy `/etc/rancher/k3s/k3s.yaml` securely to an administrator workstation, set the server address to `https://127.0.0.1:6443`, and open an SSH tunnel with `ssh -L 6443:127.0.0.1:6443 ubuntu@<vm-public-ip>` while using kubectl. Do not expose Kubernetes API port 6443 in the OCI security list. Install Argo CD in the `argocd` namespace using the upstream install manifest, then apply `gitops/argocd/application.yaml`. The OCI public IP reaches Traefik; no separate cloud load balancer is needed.

Configure the DNS A record, then install cert-manager using its official instructions. Create a `ClusterIssuer` for Let's Encrypt HTTP-01 using the Traefik ingress class. In Helm values, enable ingress and set a real hostname, the `cert-manager.io/cluster-issuer: letsencrypt-prod` annotation, and a TLS secret/host entry. Keep Argo CD reachable only through `kubectl port-forward` or a private access path. Do not publish its admin endpoint. On first Argo CD setup, retrieve the initial admin password, sign in via port-forward, rotate the password, then disable or tightly restrict the default admin account if account policy permits.

## Validate, rollback, and clean up

```bash
kubectl get nodes,pods,services,ingress -A
kubectl -n devops-hub rollout status deployment/devops-hub
kubectl -n devops-hub rollout undo deployment/devops-hub
argocd app get devops-hub
argocd app history devops-hub
```

Git rollback: revert the image-tag update commit in the DevOps repository and push the revert; Argo CD will reconcile the prior image tag. Cloud cleanup after exporting anything needed: uninstall K3s, terminate the VM, delete the boot volume if retained, and remove the VCN, gateway, security lists and DNS record. Confirm the console cost analysis returns to ₹0. Deletion is irreversible for cluster data, so capture backups before cleanup.

## Official references checked 2026-12-13

- [OCI Free Tier](https://www.oracle.com/cloud/free/) — Always Free A1 allowance, capacity caveat, free egress and eligibility rules.
- [OCI Always Free resources](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm) — A1 compute, 200 GB boot+block storage, outbound transfer, free load-balancer limits.
- [OCI price list](https://www.oracle.com/cloud/price-list/) — OKE Basic cluster pricing.
- [OKE clusters](https://docs.oracle.com/en-us/iaas/Content/ContEng/Concepts/contengclustersnodes.htm) and [Arm nodes](https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/contengrunningarmnodes.htm) — Basic managed node pools and A1 worker support.
- [OCI Free Tier FAQ](https://www.oracle.com/cloud/free/faq/) — eligibility, card verification and capacity caveats.
- [Oracle public IP overview](https://blogs.oracle.com/developers/setting-up-a-virtual-cloud-network-vcn-in-oracle-cloud-infrastructure) — Oracle states that ephemeral and reserved public IPv4 addresses are not charged.
