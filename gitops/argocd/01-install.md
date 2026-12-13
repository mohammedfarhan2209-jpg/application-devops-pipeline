# Argo CD bootstrap (private administration)

The selected cloud candidate uses single-node K3s. Argo CD is installed in-cluster and its admin UI/API stays private. Never change `argocd-server` to a public `LoadBalancer` service.

Use a reviewed, pinned Argo CD release manifest for real installations; the upstream `stable` URL below is a learning shortcut and can change over time.

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd get pods -w
kubectl -n argocd port-forward svc/argocd-server 8081:443
```

In a second terminal, retrieve the initial password directly to your terminal and sign in at `https://localhost:8081`:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

Rotate the initial password after first login. If you configure another authentication provider and local accounts, disable or tightly restrict the built-in `admin` account. Keep the port-forward open only while administering Argo CD.

Apply the scoped project and app, in order:

```bash
kubectl apply -f gitops/argocd/project.yaml
kubectl apply -f gitops/argocd/application.yaml
kubectl -n argocd get applications.argoproj.io devops-hub
```

The AppProject limits the source to this DevOps repository, destination to the app namespace, and managed resources to Deployment, Service, and Ingress. The Argo CD installation manifest itself creates cluster-scoped system resources in the `argocd` namespace as part of platform installation.
