# Phase 4: CI/CD Parity & Release Hardening

## Goal
champi-ipc CI/CD matches the canonical workflow patterns used by sibling repos, v0.1.0 is tagged and published to PyPI via commitizen-driven release.

## Deliverables

### Backend
- [ ] Add `--cov-report=xml` and `--cov-fail-under=87` to pytest addopts in `pyproject.toml`
- [ ] Add `[tool.commitizen]` section to `pyproject.toml` (cz_conventional_commits, tag_format, version_files)

### Frontend
- [ ] N/A

### Infrastructure
- [ ] Replace `ci.yml` with canonical pattern: self-hosted runner, PR-only trigger, py3.12+3.13 matrix, concurrency cancel-in-progress, coverage badge step, commit-message guard, ruff format check (drop black), security job with detect-secrets
- [ ] Replace `release.yml` with canonical pattern: push-to-main + workflow_dispatch trigger, commitizen bump, `uv build`, softprops/action-gh-release, RELEASE_TOKEN secret
- [ ] Add `pre-commit.yml` workflow (runs `pre-commit run --all-files` on PR + push to main, self-hosted)
- [ ] Add `dependency-review.yml` workflow (runs `uvx pip-audit` via `uv export` on PR)
- [ ] Add `rollback.yml` workflow (manual workflow_dispatch to revert a version tag + bump commit)
- [ ] Replace `.pre-commit-config.yaml` with canonical version: commitizen commit-msg hook, ruff (updated rev), mypy, pytest pre-push, detect-secrets, pre-commit-hooks (updated rev + check-added-large-files)
- [ ] Create `.secrets.baseline` (empty baseline for detect-secrets v1.5.0)
- [ ] Create `badges/` directory with initial coverage badge
- [ ] Tag v0.1.0 and verify PyPI publish (resolves #15)

## Done Definition
- `ci.yml` runs on self-hosted runner with py3.12+3.13 matrix and passes
- Coverage badge is auto-generated and committed on CI runs
- `detect-secrets scan` passes against `.secrets.baseline`
- `pre-commit run --all-files` passes locally
- `release.yml` can be triggered via workflow_dispatch with dry_run=true
- v0.1.0 is published to PyPI: `pip install champi-ipc==0.1.0` works
- `rollback.yml` is present and manually testable
- `dependency-review.yml` runs on PRs without errors

## Parallel work
- Workflow files (ci.yml, release.yml, pre-commit.yml, dependency-review.yml, rollback.yml) can all be written simultaneously
- `.pre-commit-config.yaml` + `.secrets.baseline` can be done alongside workflow files
- `pyproject.toml` changes (commitizen + pytest addopts) can be done alongside workflow files

## Phase dependencies
- Requires: Phase 2 deliverables (all code, CLI, docs complete)

## Complexity
- Backend: S
- Frontend: N/A
- Infra: M

## Risks
- Self-hosted runner must be available and configured for champi-ipc repo
- RELEASE_TOKEN secret must be created in repo settings
- PyPI trusted publisher or token must be configured for commitizen-driven release flow
- Switching from tag-triggered to commitizen-driven release changes the publish workflow; needs careful testing with dry_run first
