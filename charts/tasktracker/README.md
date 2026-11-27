# Assignment 4 Task Tracker Helm chart

This chart packages the database StatefulSet, backend, frontend, Services,
configuration, and optional Ingress for Argo CD delivery. It never creates a
regular Kubernetes Secret. Credentials are supplied by a platform-managed
SealedSecret named `tasktracker-credentials`.

## Validate and inspect templates

```bash
helm lint assignment-4/charts/tasktracker
helm template tasktracker assignment-4/charts/tasktracker \
  --namespace dso202-dev \
  -f assignment-4/environments/dev/values.yaml
```

## Prepare credentials

The platform layer will create the existing Secret from an encrypted
SealedSecret. Plaintext credentials must remain outside this repository. The
Assignment 4 deployment will use `kubeseal` and commit only the resulting
SealedSecret manifest.

## Assignment 4 profiles

```bash
helm template tasktracker assignment-4/charts/tasktracker \
  --namespace dso202-dev \
  -f assignment-4/environments/dev/values.yaml
```

Development uses NodePort `30080` and follows `main`. Staging uses NodePort
`30081` and follows a release tag through separate Argo CD Applications.

## Upgrade and inspect revisions

```bash
helm template tasktracker assignment-4/charts/tasktracker \
  --namespace dso202-staging \
  -f assignment-4/environments/staging/values.yaml
```
