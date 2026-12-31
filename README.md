# k8s-gitops-platform

Hands-on GitOps & supply-chain admission control lab running locally on **kind**, designed as the CD counterpart to [`raychengsc/secure-cicd-pipeline-gha`](https://github.com/raychengsc/secure-cicd-pipeline-gha).

## Architecture

The CI repository owns **building, scanning, and signing** artifacts. This GitOps CD repository owns **desired cluster state, reconciliation, PR validation, and admission verification**.

```mermaid
flowchart LR
    subgraph CI["CI Repo: secure-cicd-pipeline-gha"]
        Code["Node.js App (/live)"] --> Checks["Gitleaks + Checkov + Trivy"]
        Checks --> Build["Hardened Non-Root Image"]
        Build --> Sign["Cosign Keyless Sign (OIDC)"]
    end

    Sign -->|"Push digest + .sig"| GHCR["GHCR (ghcr.io/raychengsc/...)"]
    Sign -->|"Transparency log"| Rekor["Sigstore Rekor"]

    subgraph CD["GitOps CD Repo: k8s-gitops-platform"]
        PRCI[".github/workflows/gitops-ci.yaml<br/>(helm lint + kubeconform)"]
        Helm["charts/secure-app (dev/prod values)"]
        ArgoApps["argocd/apps (App-of-Apps)"]
        Policy["policies/kyverno (ImageValidatingPolicy)"]
    end

    subgraph Cluster["Local kind Cluster (k8s-gitops-lab)"]
        ArgoCD["ArgoCD Controller"]
        Kyverno["Kyverno v1.20 Admission Controller"]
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

## Supply-Chain Verification Flow (Cosign Keyless + Kyverno v1.20)

```mermaid
flowchart TB
    subgraph PartA["Part A — Build & Sign (GitHub Actions: ci.yml @ main)"]
        S1["1. Build & push image to GHCR<br/>Get immutable digest (sha256:...)"]
        S2["2. Cosign generates ephemeral key pair<br/>(private_key stays in RAM only)"]
        S3["3. Request short-lived OIDC JWT<br/>from GitHub (id-token: write)"]
        S4["4. Send JWT + CSR (public_key) to Fulcio<br/>Receive ~10-min X.509 cert bound to workflow identity"]
        S5["5. Sign image digest with private_key<br/>Log signature + cert to Rekor -> get SET timestamp"]
        S6["6. Push .sig artifact (sig + cert + SET) to GHCR<br/>Destroy private_key from RAM"]
        S1 --> S2 --> S3 --> S4 --> S5 --> S6
    end

    subgraph PartB["Part B — Deploy & Verify (Kubernetes prod Namespace)"]
        S7["7. Pod submitted to prod<br/>Pass Layer 1: Pod Security (restricted)"]
        S8["8. Layer 2: Kyverno ImageValidatingPolicy<br/>Resolve image digest & fetch .sig from GHCR"]
        S9["9. Verify Rekor SET + Fulcio cert chain<br/>Check identity = ci.yml@refs/heads/main"]
        S10["10. Extract public_key from cert<br/>Verify .sig matches image digest"]
        Allow(["ALLOW: Pod saved to etcd & scheduled"])
        Deny(["DENY: Pod rejected at API Server"])

        S7 --> S8
        S8 -->|".sig missing"| Deny
        S8 -->|".sig found"| S9
        S9 -->|"Invalid / wrong identity"| Deny
        S9 -->|"Valid"| S10
        S10 -->|"Mismatch"| Deny
        S10 -->|"PASS"| Allow
    end

    S6 ==>|"Immutable artifact ready"| S7
```

## Repository Layout

```text
k8s-gitops-platform/
├── .github/workflows/
│   └── gitops-ci.yaml             # PR CI: helm lint, template render, kubeconform
├── cluster/
│   ├── kind-config.yaml           # Local 2-node kind cluster (control-plane + worker)
│   └── namespaces.yaml            # dev (baseline PSS) and prod (restricted PSS)
├── charts/secure-app/
│   ├── Chart.yaml
│   ├── values.yaml                # Shared hardened defaults
│   ├── values-dev.yaml            # Dev overrides (multi-arch lab image, debug)
│   ├── values-prod.yaml           # Prod overrides (pinned Cosign-verified digest)
│   └── templates/                 # Deployment, Service, ConfigMap, PreSync Job, helpers
├── argocd/
│   ├── app-of-apps.yaml           # Root ArgoCD Application
│   ├── projects/platform-project.yaml
│   └── apps/                      # Child Applications (kyverno, dev, prod)
└── policies/kyverno/
    └── verify-cosign-signature.yaml
```

## Verification Drills Completed

| Drill | Scenario | Verified Outcome | Key SRE Takeaway |
|---|---|---|---|
| **1** | Live Drift & Self-Heal | `kubectl scale --replicas=3` reverted to `1` in ~1s | `selfHeal: true` keeps Git as single source of truth |
| **2** | Supply-Chain Admission Gate | Unsigned Pod blocked by PSS (`restricted`), hardened unsigned Pod denied by Kyverno `ImageValidatingPolicy` (`no signatures found`) | Defense-in-depth at API Server admission (`failurePolicy: Fail`) |
| **3** | Bad Image Tag & Rollback | Bad tag stayed `ErrImagePull` while old Pod stayed `1/1 Running`; `git revert` restored `Synced / Healthy` | Zero-downtime `RollingUpdate` + audit-safe Git rollback |
| **4** | ConfigMap Rollout (Pos & Neg) | With `checksum/config`, Pod rolled cleanly (`debug` -> `warn`); without it, ConfigMap changed while Pod stayed stale | Fail fast to prevent latent config drift |
| **5** | `prune: true` vs `prune: false` | Deleting a `ConfigMap` in Git auto-deleted it in `dev`, kept it in `prod` (`OutOfSync`) | Protects `prod` from accidental mass deletion |
| **6** | `PreSync` Hook Job | Invalid `LOG_LEVEL` exited `1`; sync halted before updating `ConfigMap` or `Deployment` | Runtime gate protects `etcd`; keep failed Pods for logs |
| **7** | `selfHeal` vs HPA | `ignoreDifferences` + `RespectIgnoreDifferences=true` kept live `replicas=3` `Synced / Healthy` | Prevents ArgoCD from overwriting HPA scaling during syncs |
| **8** | `AppProject` Least-Privilege | Rogue app targeting `kube-system` rejected with `InvalidSpecError` | Blocks confused-deputy escalation beyond allowed namespaces/resources |

## Prerequisites & Privacy

- Docker Desktop (or Colima / OrbStack)
- `kind`, `kubectl`, `helm`, `cosign`

> **Privacy & Git Hygiene:** Configure your GitHub noreply email before committing:
> ```bash
> git config user.email "<ID>+<username>@users.noreply.github.com"
> ```
> Never commit secrets, tokens, or PII to this repository.

## Quick Start (Local `kind`)

```bash
# 1. Create cluster and namespaces
kind create cluster --config cluster/kind-config.yaml
kubectl apply -f cluster/namespaces.yaml

# 2. Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl rollout status deployment/argocd-server -n argocd --timeout=180s

# 3. Install Kyverno
helm repo add kyverno https://kyverno.github.io/kyverno/
helm repo update
helm install kyverno kyverno/kyverno -n kyverno --create-namespace --wait

# 4. Bootstrap App-of-Apps
kubectl apply -f argocd/projects/platform-project.yaml
kubectl apply -f argocd/app-of-apps.yaml

# 5. Access ArgoCD UI (port-forward)
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d && echo
kubectl port-forward svc/argocd-server -n argocd 8080:443
```
Open `https://localhost:8080` and log in as `admin`.

## Notes on Apple Silicon (`arm64`) Local Labs

The upstream image in `raychengsc/secure-cicd-pipeline-gha` (`sha256:8a62b829...`) is verified via `cosign verify` but currently built for `linux/amd64`. To test ArgoCD reconciliation locally on Apple Silicon without modifying the CI repository, `values-dev.yaml` uses the multi-arch non-root image `nginxinc/nginx-unprivileged:1.27-alpine`, while `values-prod.yaml` remains pinned to the Cosign-verified immutable digest.
