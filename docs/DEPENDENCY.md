# Development Dependencies

This document describes the local tools needed to develop, document, and test the `nuc-argocd` Helm chart.

Primary local entry points:

- `make lint`
- `make docs`
- `make test-unit`
- `make test-compat`
- `make test-smoke`
- `make test-e2e`

## Dependency Matrix

| Tool | Why it is needed | Required for |
|------|------------------|--------------|
| `git` | repository operations and tag-based compatibility checks | development, `make test-compat` |
| `helm` | linting, templating, and install flows | all workflows |
| `helm-unittest` | chart unit test plugin | `make test-unit` |
| `python3` | smoke-test runner | `make test-smoke`, `make test-smoke-fast` |
| `PyYAML` | smoke-test Python dependency | `make test-smoke`, `make test-smoke-fast` |
| `kubeconform` | schema validation in smoke tests and CI parity checks | `example-kubeconform`, optional local validation |
| `pre-commit` | local hook manager for README generation | documentation workflow |
| `helm-docs` | README values-table generator | `make docs` |
| `docker` | `kind` runtime and optional `helm-docs` container fallback | `make test-e2e`, optional `make docs` |
| `kubectl` | cluster verification in e2e tests | `make test-e2e` |
| `kind` | disposable local Kubernetes cluster for e2e | `make test-e2e` |

## Repository Defaults

- `kubeconform`: `v0.6.7` in CI
- `kindest/node`: `v1.35.0` in `tests/e2e/test-e2e.sh`
- `KUBE_VERSION`: `1.35.2` for `kubeconform`
- `ARGOCD_CRD_REF`: `master` in `tests/e2e/test-e2e.sh`

## Quick Setup

Example on Homebrew:

```bash
brew install git helm kubectl kind kubeconform pre-commit python
brew install norwoodj/tap/helm-docs
pip3 install -r tests/smokes/requirements.txt
helm plugin install https://github.com/helm-unittest/helm-unittest.git
```

After installing tools:

```bash
make hooks-install
helm plugin list
pre-commit --version
```

## Verification Commands

```bash
git --version
helm version
kubectl version --client
kind version
docker version
python3 --version
pre-commit --version
kubeconform -v
helm plugin list
make lint
make test-smoke-fast
```

Run heavier checks when dependencies are available:

```bash
make test-unit
make test-compat
make test-smoke
make test-e2e
make docs
```
