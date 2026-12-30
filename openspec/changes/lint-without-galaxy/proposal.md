## Why

The `Ansible Lint` check runs `ansible/ansible-lint-action@v6.16.0`, which lets ansible-lint reach
Ansible Galaxy before it lints. Galaxy has answered `503 Service Unavailable` for days, so a run can
fail without linting anything, and a real lint failure looks the same as the outage. The job also
runs on a GitHub-hosted runner, while every pipeline is meant to run on the cluster's own runners.

## What Changes

- The `build` job (check name `Ansible Lint`) drops the action. It installs the pinned
  `ansible-core` and `ansible-lint` from a new `requirements.txt` with a pinned
  `actions/setup-python`, then runs `ansible-lint --offline`, the same command as a local run.
- The role uses only `ansible.builtin` modules, so no collection is installed and Galaxy is never
  contacted.
- Every job runs on `runs-on: yakir`; `.github/actionlint.yaml` declares the label.
- OpenSpec is initialised in the repository, with the shared `openspec-archive.yml` workflow
  (also on `yakir`).

## Capabilities

### New Capabilities
- `ci-lint`: how the repository's CI lints the role and where its jobs run.

### Modified Capabilities

## Impact

- Branch: `ci/lint-without-galaxy`
- Files: `.github/workflows/ansible-lint.yml`, `.github/workflows/openspec-archive.yml` (new,
  verbatim copy), `.github/actionlint.yaml` (new), `requirements.txt` (new), `openspec/` (new).
- No change to the role's tasks or defaults. PR title type `ci`: no release.
- Needs the `yakir-ansible-role-repos` scale set (already live). The archive workflow needs the
  `OPENSPEC_ARCHIVE_TOKEN` repository secret to publish its PR.
