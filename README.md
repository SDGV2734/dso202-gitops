# DSO202 Assignment 4 Final Report

## GitOps Delivery of the Task Tracker Application

**Repository:** `dso202-gitops`  
**Application:** Three-tier Task Tracker  
**Cluster:** `kind-dso202-gitops`  


## Executive summary

This assignment extends the Task Tracker application from the earlier assignments into a GitOps-managed Kubernetes delivery workflow. The implementation uses Helm for application packaging, Argo CD for continuous delivery, Sealed Secrets for encrypted credentials, separate development and staging environments, and a dedicated kind cluster for local validation.

The development and staging workloads were deployed through Argo CD. The database runs as a StatefulSet with persistent storage, while the backend and frontend run as Deployments. Development follows the `main` branch with automated synchronization. Staging follows a release tag and uses manual promotion.

The rebuild exercise also demonstrated that the cluster can be recreated from the repository. The Sealed Secrets private key was backed up outside the repository and restored during the rebuild so that encrypted credentials could be recovered.

## Objectives

The project addressed the following objectives:

- Package the Task Tracker application as a reusable Helm chart.
- Separate environment-specific configuration from application templates.
- Deploy development and staging through Argo CD Applications.
- Use an App-of-Apps structure for GitOps bootstrap and platform resources.
- Store credentials as SealedSecrets instead of ordinary Kubernetes Secrets in Git.
- Apply resource quotas, limits, RBAC, and namespace isolation.
- Validate release promotion, rollback, drift recovery, and cluster rebuild behavior.
- Produce reproducible evidence for the implementation and validation activities.

## Architecture

The solution uses one kind cluster with a Kubernetes control plane and two worker nodes. Argo CD runs inside the cluster and watches the GitOps repository. The root Application discovers the platform and workload Applications.

```text
GitHub repository
        |
        v
     Argo CD
        |
        +--> platform-dev       --> dso202-dev
        +--> platform-staging   --> dso202-staging
        +--> sealed-secrets     --> sealed-secrets
        +--> tasktracker-dev    --> main branch
        +--> tasktracker-staging--> release tag
                                      |
                                      v
                            Helm Task Tracker chart
                                      |
                 +--------------------+--------------------+
                 |                    |                    |
           PostgreSQL DB          Backend API          Frontend
           StatefulSet            Deployment           Deployment
```

The database uses a headless Service and a PersistentVolumeClaim. The backend is exposed internally through a ClusterIP Service. The frontend is exposed through a NodePort Service on port `30080` in development and `30081` in staging.

## Repository structure

```text
assignment-4/
├── argocd/
│   ├── applications/
│   └── projects/
├── bootstrap/
│   ├── argocd/
│   └── root/
├── charts/tasktracker/
├── cluster/kind-cluster.yaml
├── environments/
│   ├── dev/values.yaml
│   └── staging/values.yaml
├── platform/
│   ├── dev/
│   └── staging/
├── screenshots/
└── FINAL_REPORT.md
```

## Implementation

### Helm packaging

The `charts/tasktracker` chart contains templates for the database StatefulSet, database Service, backend and frontend Deployments, Services, ConfigMap, persistent storage, and smoke-test Job. The chart does not create ordinary Secrets or platform-level resources.

Environment differences are defined in:

- `environments/dev/values.yaml`
- `environments/staging/values.yaml`

The chart uses Argo CD sync waves so that the ConfigMap and database Service are created before the database and backend workloads. This prevents startup failures caused by missing configuration or service dependencies.

### Argo CD

Argo CD was installed from the pinned v3.5.6 manifest. The root Application manages the Applications stored under `argocd/applications`.

Development uses automated synchronization with pruning and self-healing. Staging uses a release tag and manual promotion. The release tags created during implementation were:

- `v1.0.0` for the initial workload release.
- `v1.0.1` for the database Service ordering fix.
- `v1.0.2` for the smoke-test deadline improvement.

### Sealed Secrets

Database credentials are represented in Git as encrypted SealedSecret manifests. The controller creates the usable `tasktracker-credentials` Secret in each environment namespace.

For the cluster rebuild, the Sealed Secrets private key was backed up outside the repository and restored into the rebuilt cluster. The restored key was registered as active, allowing the encrypted credentials to be decrypted again.

### Platform controls

The platform layer includes:

- Dedicated `dso202-dev` and `dso202-staging` namespaces.
- ResourceQuota and LimitRange objects.
- Namespace-scoped Roles and RoleBindings.
- Dedicated service accounts.
- Separate platform and workload Argo CD Projects.

## Validation results

| Validation area | Result |
|---|---|
| Kind cluster creation | Completed |
| Argo CD installation | Completed |
| Root App-of-Apps | Completed |
| Development deployment | Healthy before rebuild |
| Staging deployment | Healthy before rebuild |
| Helm chart linting | Passed |
| Sealed Secrets decryption | Recovered during rebuild |
| Drift self-healing | Demonstrated by scaling the frontend to zero and observing recovery |
| Release rollback | Demonstrated through the `v1.0.1` Git revision and restored to `v1.0.2` |
| Smoke-test Jobs | Completed before the rebuild |
| Cluster rebuild | Completed |
| Post-rebuild convergence | Still progressing when evidence was captured |

The cluster rebuild successfully recreated the kind nodes, Argo CD, namespaces, platform resources, and workload Applications from Git. The post-rebuild workload rollout was still converging because of slow image pulls and intermittent local kind API timeouts.

## Evidence

The following screenshots were captured from a single Terminal window using separate tabs. They show live command output rather than generated diagrams.

### Cluster and Argo CD status

![Cluster and Argo CD status](screenshots/terminal-only-01-cluster-and-argocd.png)

### Development resources

![Development resources](screenshots/terminal-only-02-development-resources.png)

### Staging resources

![Staging resources](screenshots/terminal-only-03-staging-resources.png)

### Helm and application validation

![Validation commands](screenshots/terminal-only-04-validation.png)

### Cluster rebuild status

![Cluster rebuild status](screenshots/phase13-rebuild-status.png)

### Post-rebuild workload evidence

![Post-rebuild workloads](screenshots/phase13-post-rebuild-workloads.png)

## Reproducibility commands

Create the cluster:

```bash
kind create cluster --config cluster/kind-cluster.yaml --wait 120s
```

Install Argo CD:

```bash
kubectl apply -k bootstrap/argocd --server-side --force-conflicts
```

Apply the root GitOps resources:

```bash
kubectl apply -f bootstrap/root/platform-project.yaml
kubectl apply -f bootstrap/root/root-app.yaml
```

Check the applications:

```bash
kubectl get applications -n argocd
```

Validate the Helm chart:

```bash
helm lint charts/tasktracker
```

Verify workload resources:

```bash
kubectl get pods,services,deployments,statefulsets,jobs -n dso202-dev
kubectl get pods,services,deployments,statefulsets,jobs -n dso202-staging
```

## Limitations and final status

The implementation and the main GitOps workflow are complete. The final post-rebuild health check was not fully settled at the time of report preparation because the local Docker Desktop and kind runtime experienced intermittent API TLS timeouts and slow image pulls. The report records this status to keep the evidence aligned with the observed cluster state.

The repository contains the implementation, release history, encrypted platform credentials, rebuild evidence, and Terminal screenshots required to reproduce and assess the work.

## Conclusion

The Task Tracker was transformed into a structured GitOps deployment managed through Helm and Argo CD. The repository separates application packaging, environment configuration, platform controls, and bootstrap resources. Sealed Secrets protects credentials, Argo CD manages reconciliation, and the cluster rebuild exercise demonstrates recovery from a clean local Kubernetes environment.
