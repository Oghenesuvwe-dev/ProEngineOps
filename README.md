# Flux Fleet - GitOps Multi-Cluster Management

GitOps-based Kubernetes fleet management using FluxCD for multi-cluster, multi-tenant deployments.

## Overview

This repository manages Kubernetes cluster configurations, infrastructure components, and tenant onboarding using FluxCD's GitOps approach. Changes to this repository automatically sync to connected clusters.

## Repository Structure

```
flux-fleet/
├── clusters/           # Cluster-specific configurations
│   ├── production/     # Production cluster config
│   └── staging/        # Staging cluster config
├── infrastructure/     # Shared infrastructure components
├── projects/           # Tenant/project onboarding specs
│   ├── base/          # Base tenant configurations
│   └── staging/       # Staging-specific tenants
└── docs/              # Documentation
```

## Three-Repository Strategy

### 1. Flux Fleet Repository (This Repo)
Managed by: SRE/Platform Engineers

Contains:
- Cluster configurations for all environments
- Cluster-wide infrastructure (ingress controllers, secrets)
- Tenant onboarding specifications

### 2. Project Deployment Repository
Managed by: Developers + SREs

Contains:
- Flux sync manifests (GitRepository, Kustomization, HelmRelease)
- Helm charts
- Kubernetes manifests with Kustomize overlays

### 3. Application Source Repository
Managed by: Developers

Contains:
- Application source code
- Dockerfile
- CI/CD pipelines

## Prerequisites

- Kubernetes cluster (1.21+)
- kubectl configured
- Flux CLI installed
- GitHub personal access token

## Quick Start

### Install Flux CLI

```bash
curl -s https://fluxcd.io/install.sh | sudo bash
```

### Bootstrap Staging Cluster

```bash
flux bootstrap github \
  --owner=<your-github-org> \
  --repository=flux-fleet \
  --branch=main \
  --path=clusters/staging \
  --personal
```

### Bootstrap Production Cluster

```bash
flux bootstrap github \
  --owner=<your-github-org> \
  --repository=flux-fleet \
  --branch=main \
  --path=clusters/production \
  --personal
```

### Verify Installation

```bash
flux check
kubectl get pods -n flux-system
```

## Onboarding a New Tenant

### Step 1: Create Tenant Namespace

Create file: `projects/staging/my-app.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: my-app
  labels:
    tenant: my-app
---
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: my-app
  namespace: my-app
spec:
  interval: 1m
  url: https://github.com/org/my-app-deploy
  ref:
    branch: main
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: my-app
  namespace: my-app
spec:
  interval: 5m
  path: ./staging
  prune: true
  sourceRef:
    kind: GitRepository
    name: my-app
```

### Step 2: Commit and Push

```bash
git add projects/staging/my-app.yaml
git commit -m "Add my-app tenant to staging"
git push
```

### Step 3: Verify Deployment

```bash
flux get kustomizations -n my-app
kubectl get pods -n my-app
```

## Common Operations

### Check Flux Status

```bash
flux get all
flux get sources git
flux get kustomizations
```

### Force Reconciliation

```bash
flux reconcile source git flux-system
flux reconcile kustomization flux-system
```

### Suspend/Resume Reconciliation

```bash
flux suspend kustomization my-app
flux resume kustomization my-app
```

### View Logs

```bash
flux logs --follow
kubectl logs -n flux-system deploy/source-controller
```

## Rollback Procedure

### Option 1: Git Revert

```bash
git revert <commit-hash>
git push
```

### Option 2: Manual Reconcile to Previous Version

```bash
flux reconcile kustomization my-app --with-source
```

## Disaster Recovery

### Rebuild Cluster from Scratch

1. Create new Kubernetes cluster
2. Bootstrap Flux pointing to this repository
3. Flux automatically restores all configurations

```bash
flux bootstrap github \
  --owner=<your-github-org> \
  --repository=flux-fleet \
  --branch=main \
  --path=clusters/production \
  --personal
```

## Security Best Practices

- Never commit secrets directly to Git
- Use Sealed Secrets or SOPS for encrypted secrets
- Implement RBAC for tenant isolation
- Use separate namespaces per tenant
- Enable Pod Security Standards
- Regularly update Flux components

## Monitoring and Alerts

### Check Reconciliation Status

```bash
flux get kustomizations --watch
```

### Set Up Alerts

Configure Flux notification controller to send alerts to Slack/Teams/PagerDuty when reconciliation fails.

## Troubleshooting

### Flux Not Syncing

```bash
flux check
flux logs
kubectl describe kustomization <name> -n flux-system
```

### Reconciliation Errors

```bash
flux get kustomizations
flux reconcile kustomization <name> --with-source
```

### Check Events

```bash
kubectl get events -n flux-system --sort-by='.lastTimestamp'
```

## Contributing

1. Create feature branch
2. Make changes
3. Test in staging cluster
4. Create pull request
5. SRE reviews and merges
6. Changes auto-deploy to clusters

## Maintenance

### Update Flux Components

```bash
flux install --export > clusters/production/flux-system/gotk-components.yaml
git add clusters/production/flux-system/gotk-components.yaml
git commit -m "Update Flux components"
git push
```

### Prune Unused Resources

```bash
flux suspend kustomization <name>
kubectl delete namespace <name>
flux delete kustomization <name>
```

## References

- FluxCD Documentation: https://fluxcd.io/docs/
- GitOps Principles: https://opengitops.dev/
- Kubernetes Documentation: https://kubernetes.io/docs/

## License

MIT License - See LICENSE file for details

## Support

For issues or questions:
- Create GitHub issue
- Contact SRE team
- Check FluxCD community Slack
