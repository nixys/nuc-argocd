# Agent Guide

This repository is a single-root Helm chart for rendering Argo CD resources from a generic values contract.

## Repository Rules

- Keep one chart at the repository root.
- Keep templates thin and move shared rendering logic into `templates/_helpers.tpl`.
- Keep `values.yaml` minimal so the default render is empty.
- Keep `values.yaml.example` comprehensive enough to exercise every supported kind.
- Keep docs, tests, and CI aligned with the actual chart contract in the same change.

## Supported Kinds

- `Application`
- `ApplicationSet`
- `AppProject`

Do not add Argo CD CRDs as chart templates in this repository. The chart renders CRD-backed resources only.

## Test Layers

- `tests/units/` for helper behavior and representative manifest assertions
- `tests/smokes/` for render-path and schema scenarios without a live cluster
- `tests/e2e/` for local install checks against a disposable `kind` cluster with Argo CD CRDs installed

## Change Discipline

When changing the chart:

1. update templates and values contract
2. align unit, smoke, and e2e fixtures
3. align documentation
4. run a compact verification pass

## Verification Baseline

```bash
git diff --check
helm lint . -f values.yaml.example
helm template smoke . -f values.yaml.example
bash -n tests/e2e/test-e2e.sh
sh -n tests/units/backward_compatibility_test.sh
python3 -m py_compile tests/smokes/helpers/argparser.py tests/smokes/run/smoke.py tests/smokes/scenarios/smoke.py tests/smokes/steps/*.py
```
