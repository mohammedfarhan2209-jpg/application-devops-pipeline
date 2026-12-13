# Ingress for the selected K3s architecture

The selected candidate uses K3s' bundled Traefik ingress controller. Do not apply the old AWS-specific NGINX manifest here; that configuration provisions AWS resources and is not part of the ₹0 plan.

Traefik and K3s ServiceLB are installed by default. Restrict OCI inbound rules to TCP 80 and 443 for public traffic, and SSH from your own current address. Keep Kubernetes API port 6443 and Argo CD private.

The Helm chart disables ingress until you have a DNS name and HTTPS issuer. Configure the hostname, class `traefik`, TLS secret, and cert-manager issuer annotation in the chart values before enabling it. The app routes (`/home`, `/courses`, `/about`, `/contact`) are preserved by the ingress path and require no rewrite rule.
