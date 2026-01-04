# Quick Start Guide

## Prerequisites

- Kubernetes cluster (v1.21+)
- kubectl installed and configured
- GitHub account with personal access token
- Flux CLI installed

## Install Flux CLI

### macOS
```bash
brew install fluxcd/tap/flux
```

### Linux
```bash
curl -s https://fluxcd.io/install.sh | sudo bash
```

### Windows
```bash
choco install flux
```

## Bootstrap Your First Cluster

### 1. Export GitHub Token

```bash
export GITHUB_TOKEN=<your-token>
export GITHUB_USER=<your-username>
```

### 2. Check Prerequisites

```bash
flux check --pre
```

### 3. Bootstrap Staging Cluster

```bash
flux bootstrap github \
  --owner=$GITHUB_USER \
  --repository=flux-fleet \
  --branch=main \
  --path=clusters/staging \
  --personal
```

### 4. Verify Installation

```bash
flux check
kubectl get pods -n flux-system
flux get sources git
```

## Deploy Your First Application

### 1. Create Tenant Configuration

Create `projects/staging/demo-app.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: demo-app
---
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: demo-app
  namespace: demo-app
spec:
  interval: 1m
  url: https://github.com/your-org/demo-app-deploy
  ref:
    branch: main
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: demo-app
  namespace: demo-app
spec:
  interval: 5m
  path: ./
  prune: true
  sourceRef:
    kind: GitRepository
    name: demo-app
```

### 2. Commit and Push

```bash
git add projects/staging/demo-app.yaml
git commit -m "Add demo-app tenant"
git push
```

### 3. Watch Deployment

```bash
flux get kustomizations --watch
kubectl get pods -n demo-app
```

## Common Commands

### Check Status
```bash
flux get all
flux get sources git
flux get kustomizations
```

### Force Sync
```bash
flux reconcile source git flux-system
flux reconcile kustomization flux-system
```

### View Logs
```bash
flux logs --follow
```

### Suspend/Resume
```bash
flux suspend kustomization demo-app
flux resume kustomization demo-app
```

## Next Steps

1. Review main README.md for detailed documentation
2. Set up production cluster
3. Configure infrastructure components
4. Implement RBAC and security policies
5. Set up monitoring and alerts

## Troubleshooting

### Flux Not Installing
```bash
flux check --pre
kubectl get pods -n flux-system
```

### Reconciliation Failing
```bash
flux get kustomizations
flux logs
kubectl describe kustomization <name> -n flux-system
```

### Check Events
```bash
kubectl get events -n flux-system --sort-by='.lastTimestamp'
```

## Getting Help

- FluxCD Documentation: https://fluxcd.io/docs/
- FluxCD Slack: https://cloud-native.slack.com/
- GitHub Issues: Create issue in this repository
