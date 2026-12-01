# DSO202 Assignment 4: GitOps Delivery with Argo CD

This repository contains the GitOps deployment for a three-tier Task Tracker
application. Helm packages the database, backend, and frontend; Argo CD
continuously reconciles the desired state from Git; and Sealed Secrets protects
database credentials.

**Full assignment report:** The complete report is available in the
[dso202-gitops repository](https://github.com/SDGV2734/dso202-gitops), in
[FINAL_REPORT.md](FINAL_REPORT.md).

## Environments

| Environment | Namespace | Source revision | Sync policy | Frontend port |
|---|---|---|---|---|
| Development | `dso202-dev` | `main` | Automated, with prune and self-heal | `30080` |
| Staging | `dso202-staging` | `v1.0.2` | Manual promotion | `30081` |

Both environments are deployed to the `kind-dso202-gitops` cluster. The
database runs as a StatefulSet with persistent storage; the backend and
frontend run as Deployments. Platform resources, including namespaces,
quotas, limits, RBAC, and sealed credentials, are managed separately from the
application chart.

## Repository layout

```text
.
├── argocd/
│   ├── applications/     # Platform and workload Argo CD Applications
│   └── projects/         # Argo CD project definitions
├── bootstrap/
│   ├── argocd/           # Argo CD installation configuration
│   └── root/             # Initial App-of-Apps resources
├── charts/tasktracker/   # Reusable application Helm chart
├── cluster/              # kind cluster configuration
├── environments/
│   ├── dev/              # Development Helm values
│   └── staging/          # Staging Helm values
├── platform/
│   ├── dev/              # Development namespace controls and SealedSecret
│   └── staging/          # Staging namespace controls and SealedSecret
├── screenshots/          # Validation and rebuild evidence
└── FINAL_REPORT.md       # Detailed implementation report and results
```

## Prerequisites

- Docker (or a compatible container runtime)
- `kind`
- `kubectl`
- Helm 3

## Bootstrap a local cluster

From the repository root, create the cluster and install Argo CD:

```bash
kind create cluster --config cluster/kind-cluster.yaml --wait 120s
kubectl apply -k bootstrap/argocd --server-side --force-conflicts
```

After Argo CD is ready, apply the platform project and root Application:

```bash
kubectl apply -f bootstrap/root/platform-project.yaml
kubectl apply -f bootstrap/root/root-app.yaml
```

The root Application discovers the Applications under `argocd/`. Development
then tracks `main` and syncs automatically; staging tracks the `v1.0.2`
release tag and requires manual synchronization in Argo CD.

## Validate and inspect

Lint the chart:

```bash
helm lint charts/tasktracker
```

List Argo CD Applications and workload resources:

```bash
kubectl get applications -n argocd
kubectl get pods,services,deployments,statefulsets,jobs -n dso202-dev
kubectl get pods,services,deployments,statefulsets,jobs -n dso202-staging
```

The frontend is exposed through the kind host ports `30080` (development)
and `30081` (staging).

## Credentials

Database credentials are stored in Git only as SealedSecret manifests. Keep
plaintext credentials and the Sealed Secrets private key outside this
repository. The private key is needed to restore sealed credentials when
rebuilding the cluster; do not commit it.

## Validation status

The report documents successful chart linting, Argo CD setup, release
promotion and rollback, drift self-healing, and cluster recreation. At the
time the report was prepared, post-rebuild workloads were still converging
because of slow image pulls and intermittent local kind API timeouts. See
[FINAL_REPORT.md](FINAL_REPORT.md) for detailed results and screenshots.
