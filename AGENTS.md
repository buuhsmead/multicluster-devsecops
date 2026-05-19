# Agent Guidelines - Multicluster DevSecOps

## Repository Overview

Validated Patterns repository for multicluster DevSecOps deployments using Red Hat OpenShift GitOps (ArgoCD), ACM, ACS, and Quay.

## Architecture

**Three-cluster model:**
- **Hub** (`values-hub.yaml`): ACM, ACS Central, Quay, Vault, External Secrets
- **Development** (`values-development.yaml`): CI/CD pipelines, testing, ACS Secured
- **Production** (`values-production.yaml`): Application workloads, ACS Secured

**Entry points:**
- `pattern.sh` → `common/scripts/pattern-util.sh` (utility container wrapper)
- `Makefile` → `common/Makefile` (all targets delegated)
- Charts: `charts/hub/*`, `charts/region/*`, `charts/all-in-one/`

## Prerequisites

- `podman` ≥ 4.3.0 (containerized utilities)
- `oc` CLI (OpenShift)
- `helm` (template rendering)
- `ansible` with `kubernetes.core` collection (imperative actions)
- `yq` (YAML processing)

## Commands

**Deploy:**
```bash
make operator-deploy        # Install pattern via helm + oc apply
make uninstall              # Remove pattern
make show                   # Preview helm templates
make validate-prereq        # Check prerequisites
make validate-origin        # Verify git branch exists
make validate-cluster       # Check cluster connectivity
make validate-schema        # Validate values files against schema
```

**Secrets:**
```bash
make load-secrets                     # Process secrets to backend
make secrets-backend-vault            # Configure Vault + ESO
make secrets-backend-kubernetes       # Configure K8s secrets + ESO
make secrets-backend-none             # Remove secrets management
```

**Preview:**
```bash
make preview-hub          # Render hub cluster templates
make preview-devel        # Render development cluster templates
make preview-production   # Render production cluster templates
make preview-all          # Render all (experimental)
```

**Lint/Test:**
```bash
make super-linter         # Run super-linter locally (podman)
make qe-tests             # Run QE interop tests (requires KUBECONFIG_*)
```

## Configuration Files

| File | Purpose |
|------|---------|
| `values-global.yaml` | Global settings (git repo, quay org, namespaces) |
| `values-hub.yaml` | Hub cluster apps (ACM, ACS, Quay, Vault) |
| `values-development.yaml` | Dev cluster apps (pipelines, testing tools) |
| `values-production.yaml` | Production cluster apps |
| `overrides/values-{AWS,GCP,Azure}.yaml` | Platform-specific overrides |

## Key Conventions

- **Git workflow**: Branch name must exist on remote; `TARGET_BRANCH` auto-detected
- **Secrets**: Template at `values-secret.yaml.template`; processed by `process-secrets.sh`
- **Platform detection**: `global.clusterPlatform` selects override file automatically
- **MultiSource**: `main.multiSourceConfig.enabled: true` required for slim common/ subtree
- **Containerized runs**: `pattern-util.sh` runs in utility container; `$HOME` mounted to `/root`

## Testing Notes

Interop tests (`tests/interop/run_tests.sh`) require:
- `KUBECONFIG` (hub), `KUBECONFIG_DEVEL`, `KUBECONFIG_PROD`
- `INFRA_PROVIDER` environment variable
- pytest with custom test scripts

## CI/CD

- GitHub Actions: super-linter on push/PR
- Linters: YAML, Markdown, Shell, JSON (Ansible, Bash, Python disabled)
- Excludes: `common/` directory from linting
