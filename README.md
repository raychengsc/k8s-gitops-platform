# k8s-gitops-platform

Minimal, hands-on GitOps & supply-chain admission control lab running locally on **kind**, designed as the CD counterpart to [`raychengsc/secure-cicd-pipeline-gha`](https://github.com/raychengsc/secure-cicd-pipeline-gha).

## Architecture

The CI repository owns **building, scanning, and signing** artifacts. This GitOps CD repository owns **desired cluster state, reconciliation, and admission verification**.

```mermaid
flowchart LR
    subgraph CI["CI Repo: secure-cicd-pipeline-gha"]
        Code["Node.js App (/live)"] --> Checks["Gitleaks + Checkov + Trivy"]
        Checks --> Build["Hardened Non-Root Image"]
        Build --> Sign["Cosign Keyless Sign (OIDC)"]
    end

    Sign -->|"Push digest"| GHCR["GHCR (ghcr.io/raychengsc/...)"]
    Sign -->|"Transparency log"| Rekor["Sigstore Rekor"]

    subgraph CD["GitOps CD Repo: k8s-gitops-platform"]
        Helm["charts/secure-app (dev/prod values)"]
        ArgoApps["argocd/apps (App-of-Apps)"]
        Policy["policies/kyverno (ClusterPolicy)"]
    end

    subgraph Cluster["Local kind Cluster (k8s-gitops-lab)"]
        ArgoCD["ArgoCD Controller"]
        Kyverno["Kyverno Admission Controller"]
        Dev["Namespace: dev (baseline)"]
        Prod["Namespace: prod (restricted)"]
    end

    CD -->|"Pull & reconcile"| ArgoCD
    ArgoCD -->|"Sync wave -1"| Kyverno
    ArgoCD -->|"Sync wave 1"| Dev
    ArgoCD -->|"Sync wave 2"| Prod
    Kyverno -->|"Verify signature & digest"| Rekor
    GHCR -->|"Pull image"| Dev
    GHCR -->|"Pull verified digest"| Prod
```

## Repository Layout

```text
k8s-gitops-platform/
├── cluster/
│   ├── kind-config.yaml           # Local 2-node kind cluster (control-plane + worker)
│   └── namespaces.yaml            # dev (baseline PSS) and prod (restricted PSS)
├── charts/secure-app/
│   ├── Chart.yaml
│   ├── values.yaml                # Shared hardened defaults
│   ├── values-dev.yaml            # Dev overrides (1 replica, debug)
│   ├── values-prod.yaml           # Prod overrides (2 replicas, info)
│   └── templates/                 # Deployment, Service, ConfigMap, helpers
├── argocd/
│   ├── app-of-apps.yaml           # Root ArgoCD Application
│   ├── projects/platform-project.yaml
│   └── apps/                      # Child Applications (kyverno, dev, prod)
└── policies/kyverno/
    └── verify-cosign-signature.yaml
```

## Prerequisites

- Docker Desktop (or Colima / OrbStack)
- `kind`, `kubectl`, `helm`, `cosign`

> **Privacy & Git Hygiene:** Configure your Git commit email with your GitHub noreply address before committing:
> ```bash
> git config user.email "<ID>+<username>@users.noreply.github.com"
> ```
> Never commit secrets, tokens, or PII to this repository.

## Quick Start (Local `kind`)

### 1. Create the cluster and namespaces

```bash
kind create cluster --config cluster/kind-config.yaml
kubectl apply -f cluster/namespaces.yaml
```

### 2. Install ArgoCD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl rollout status deployment/argocd-server -n argocd --timeout=180s
```

### 3. Install Kyverno

```bash
helm repo add kyverno https://kyverno.github.io/kyverno/
helm repo update
helm install kyverno kyverno/kyverno -n kyverno --create-namespace --wait
```

### 4. Bootstrap ArgoCD (App-of-Apps)

Push this repository to `https://github.com/raychengsc/k8s-gitops-platform.git` (`main` branch), then apply the least-privilege `AppProject` and root `Application`:

```bash
kubectl apply -f argocd/projects/platform-project.yaml
kubectl apply -f argocd/app-of-apps.yaml
```

### 5. Access the ArgoCD UI (optional)

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d && echo
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open `https://localhost:8080` and log in as `admin`.

### 6. Smoke-test the app

```bash
kubectl get applications -n argocd
kubectl get pods -n dev -n prod
kubectl port-forward svc/secure-app -n prod 3000:80
curl http://localhost:3000/live
# Expected: {"status":"live"}
```

## Progressive Break / Fix Drills

Once the baseline is healthy, practice diagnosing failures with the **Build -> Break -> Inspect -> Fix -> Explain** loop:

1. **Drift & Self-Heal**: Manually mutate live cluster state and observe ArgoCD reconciliation.
2. **Supply-Chain Gate**: Attempt to run an unsigned image inside `prod` and inspect admission rejection.
3. **Bad Release / Rollback**: Introduce a failing image tag via Git and diagnose `CrashLoopBackOff` / rollout recovery.
4. *(Bonus)* **ConfigMap Rollout & Security Context**: Test `readOnlyRootFilesystem` and `checksum/config` rolling updates.
