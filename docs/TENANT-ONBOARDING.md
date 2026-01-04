# Tenant Onboarding Guide

## Overview

This guide explains how to onboard a new application/project (tenant) to the Kubernetes cluster using Flux Fleet.

## Prerequisites

- Access to flux-fleet repository
- Project deployment repository created
- Kubernetes manifests or Helm charts ready

## Onboarding Process

### Step 1: Prepare Project Deployment Repository

Create a new repository: `<project-name>-deploy`

Structure:
```
project-deploy/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
├── staging/
│   ├── kustomization.yaml
│   └── patches/
└── production/
    ├── kustomization.yaml
    └── patches/
```

### Step 2: Create Tenant Manifest

In flux-fleet repository, create: `projects/<environment>/<project-name>.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: my-project
  labels:
    tenant: my-project
    environment: staging
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: my-project-quota
  namespace: my-project
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    persistentvolumeclaims: "10"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: my-project-limits
  namespace: my-project
spec:
  limits:
  - max:
      cpu: "2"
      memory: 4Gi
    min:
      cpu: 100m
      memory: 128Mi
    type: Container
---
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: my-project
  namespace: my-project
spec:
  interval: 1m
  url: https://github.com/org/my-project-deploy
  ref:
    branch: main
  secretRef:
    name: git-credentials
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: my-project
  namespace: my-project
spec:
  interval: 5m
  path: ./staging
  prune: true
  sourceRef:
    kind: GitRepository
    name: my-project
  healthChecks:
  - apiVersion: apps/v1
    kind: Deployment
    name: my-project
    namespace: my-project
  timeout: 5m
```

### Step 3: Configure RBAC (Optional)

Create service account and role bindings:

```yaml
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-project-sa
  namespace: my-project
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: my-project-role
  namespace: my-project
rules:
- apiGroups: ["", "apps", "batch"]
  resources: ["*"]
  verbs: ["*"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: my-project-binding
  namespace: my-project
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: my-project-role
subjects:
- kind: ServiceAccount
  name: my-project-sa
  namespace: my-project
```

### Step 4: Commit and Push

```bash
git add projects/staging/my-project.yaml
git commit -m "Onboard my-project to staging"
git push
```

### Step 5: Verify Deployment

```bash
# Check Flux reconciliation
flux get kustomizations -n my-project

# Check namespace
kubectl get ns my-project

# Check resources
kubectl get all -n my-project

# Check events
kubectl get events -n my-project --sort-by='.lastTimestamp'
```

## Tenant Configuration Options

### Resource Quotas

Control resource usage per tenant:

```yaml
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    pods: "50"
    services: "10"
    persistentvolumeclaims: "10"
```

### Network Policies

Isolate tenant network traffic:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: my-project-netpol
  namespace: my-project
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: ingress-nginx
  egress:
  - to:
    - namespaceSelector: {}
```

### Pod Security Standards

Enforce security policies:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: my-project
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

## Multi-Environment Deployment

### Staging Configuration

`projects/staging/my-project.yaml`:
```yaml
spec:
  path: ./staging
  interval: 1m
```

### Production Configuration

`projects/production/my-project.yaml`:
```yaml
spec:
  path: ./production
  interval: 5m
  dependsOn:
  - name: infrastructure
```

## Secrets Management

### Using Sealed Secrets

```bash
# Install sealed-secrets controller
kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.18.0/controller.yaml

# Create sealed secret
echo -n mypassword | kubectl create secret generic my-secret \
  --dry-run=client \
  --from-file=password=/dev/stdin \
  -o yaml | \
  kubeseal -o yaml > sealed-secret.yaml
```

### Using SOPS

```bash
# Encrypt secret
sops --encrypt --age <age-key> secret.yaml > secret.enc.yaml

# Configure Flux to decrypt
spec:
  decryption:
    provider: sops
```

## Monitoring and Alerts

### Check Reconciliation Status

```bash
flux get kustomizations -n my-project --watch
```

### Configure Alerts

```yaml
apiVersion: notification.toolkit.fluxcd.io/v1beta1
kind: Alert
metadata:
  name: my-project-alert
  namespace: my-project
spec:
  providerRef:
    name: slack
  eventSeverity: error
  eventSources:
  - kind: Kustomization
    name: my-project
```

## Offboarding Process

### Step 1: Suspend Reconciliation

```bash
flux suspend kustomization my-project -n my-project
```

### Step 2: Delete Resources

```bash
kubectl delete namespace my-project
```

### Step 3: Remove from Git

```bash
git rm projects/staging/my-project.yaml
git commit -m "Offboard my-project from staging"
git push
```

## Troubleshooting

### Reconciliation Failing

```bash
flux get kustomizations -n my-project
flux logs -n my-project
kubectl describe kustomization my-project -n my-project
```

### Resource Quota Exceeded

```bash
kubectl describe resourcequota -n my-project
kubectl top pods -n my-project
```

### Network Policy Issues

```bash
kubectl describe networkpolicy -n my-project
kubectl logs <pod-name> -n my-project
```

## Best Practices

1. Use resource quotas to prevent resource exhaustion
2. Implement network policies for tenant isolation
3. Enable Pod Security Standards
4. Use separate namespaces per tenant
5. Configure health checks for deployments
6. Set appropriate reconciliation intervals
7. Use RBAC for access control
8. Encrypt secrets with Sealed Secrets or SOPS
9. Monitor reconciliation status
10. Document tenant-specific configurations

## References

- FluxCD Kustomization: https://fluxcd.io/docs/components/kustomize/
- Kubernetes Resource Quotas: https://kubernetes.io/docs/concepts/policy/resource-quotas/
- Network Policies: https://kubernetes.io/docs/concepts/services-networking/network-policies/
- Pod Security Standards: https://kubernetes.io/docs/concepts/security/pod-security-standards/
