# DSO202 Assignment 4 — GitOps Delivery with Argo CD

**Project:** Three-tier Task Tracker  
**Assignment:** DSO202 Assignment 4  
**Status:** Repository structure created; implementation in progress

## Purpose

This repository will deliver the Task Tracker through a GitOps workflow. Argo
CD will continuously compare the desired state stored in Git with the live
Kubernetes cluster and reconcile approved changes.

The application and Helm chart are carried forward from Assignments 1–3. The
Assignment 4 work adds Argo CD, environment promotion, Sealed Secrets, drift
detection, release recovery, and cluster rebuild evidence.

## Repository structure

```text
assignment-4/
├── README.md
├── .gitignore
├── cluster/
├── bootstrap/
│   ├── argocd/
│   └── root/
├── argocd/
│   ├── projects/
│   └── applications/
├── platform/
│   ├── dev/
│   └── staging/
├── charts/
│   └── tasktracker/
├── environments/
│   ├── dev/
│   └── staging/
└── docs/
    └── evidence.md
```

## Environment model

| Environment | Namespace | Git revision | Sync mode | Frontend access |
|---|---|---|---|---|
| Development | `dso202-dev` | `main` | Automated sync, prune, self-heal | NodePort `30080` |
| Staging | `dso202-staging` | Release tag | Manual sync | NodePort `30081` |

## Security boundary

The workload chart must not create namespaces, quotas, limits, RBAC objects,
or ordinary Secrets. Platform resources are delivered separately through
Argo CD. Database credentials will be committed only as SealedSecrets; the
Sealed Secrets private key will be backed up outside this repository.

## Implementation status

- [x] Assignment 4 repository layout created
- [x] Assignment 3 Helm chart copied as the starting point
- [x] Adapt chart to the Assignment 4 chart contract
- [x] Add environment values
- [x] Add dedicated kind cluster configuration
- [x] Create and verify the `dso202-gitops` kind cluster
- [x] Add and apply the pinned Argo CD bootstrap
- [x] Add AppProject and root Application manifests
- [ ] Apply the root Application after the GitHub repository is created
- [ ] Add Sealed Secrets and platform resources
- [ ] Deploy development and staging
- [ ] Complete release, drift, recovery, and rebuild exercises
- [ ] Complete `docs/evidence.md`
