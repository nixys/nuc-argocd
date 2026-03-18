# Tests

This chart uses three complementary automated test layers:

- `tests/units/` for fast `helm-unittest` suites and backward-compatibility checks
- `tests/e2e/` for kind-based chart installation against real Argo CD CRDs
- `tests/smokes/` for full render-path smoke scenarios

## Unit Tests

The unit layer verifies chart-owned behavior:

- empty render with default values
- merged labels and annotations
- release namespace fallback
- global and per-resource `apiVersion` overrides
- representative example resources from `values.yaml.example`

Run locally:

```bash
helm unittest -f 'tests/units/*_test.yaml' .
sh tests/units/backward_compatibility_test.sh
```

## E2E Tests

The e2e runner:

1. Creates a disposable `kind` cluster.
2. Installs Argo CD CRDs from `argoproj/argo-cd/manifests/crds`.
3. Installs this chart with `tests/e2e/values/install.values.yaml`.
4. Verifies `Application`, `ApplicationSet`, and `AppProject` objects with `kubectl get`.
5. Removes the cluster on exit.

Run locally:

```bash
bash tests/e2e/test-e2e.sh
make test-e2e
```

Requirements:

- `docker`
- `kind`
- `kubectl`
- `helm`
- outbound access to fetch Argo CD CRDs

Optional environment overrides:

- `CLUSTER_NAME`
- `K8S_VERSION`
- `ARGOCD_CRD_REF`
- `ARGOCD_CRD_BASE_URL`

## Smoke Tests

Smoke scenarios cover:

- `default-empty`
- `schema-invalid-list-contract`
- `rendering-contract`
- `example-render`
- `example-kubeconform`

The smoke runner stages a temporary clean chart copy containing only:

- `Chart.yaml`
- `values.yaml`
- `values.yaml.example`
- `values.schema.json`
- `templates/`

Run locally:

```bash
python3 tests/smokes/run/smoke.py
make test-smoke
make test-smoke-fast
```

## Notes

- `example-kubeconform` uses the generic CRD schema catalog and skips Argo CD kinds by default to keep local and CI runs stable when upstream schemas are incomplete.
- Backward compatibility checks require git tags to be available locally.
