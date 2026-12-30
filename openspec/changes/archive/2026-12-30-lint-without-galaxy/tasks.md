## 1. Lint without Galaxy

- [x] 1.1 Add `requirements.txt` pinning `ansible-core` 2.22.1 and `ansible-lint` 26.11.1
- [x] 1.2 Rewrite `.github/workflows/ansible-lint.yml` (job `build`, name `Ansible Lint`): `runs-on: yakir`, timeout, `permissions: contents: read`, checkout and setup-python pinned by SHA, `pip install -r requirements.txt`, `ansible-lint --offline`
- [x] 1.3 Run `ansible-lint --offline` locally with the pinned versions: passes at the `production` profile with no role change

## 2. OpenSpec and runners

- [x] 2.1 `openspec init --tools claude,opencode,antigravity`; copy `openspec-archive.yml` verbatim from the shared settings
- [x] 2.2 Add `.github/actionlint.yaml` declaring the `yakir` label; actionlint clean on all workflows

## 3. Live check

- [x] 3.1 On the PR: `Ansible Lint` runs on a `yakir-ansible-role-repos` runner pod and passes Done: on PR #1, both runs passed on `yakir-ansible-role-repos` runner pods (e.g. `yakir-ansible-role-repos-runner-292g6`), profile `production`.

## 4. Follow-ups asked during review

- [x] 4.1 Add `.github/dependabot.yml` (weekly, minor/patch grouped per ecosystem) for every manifest Dependabot supports; list the uncovered pins in its header. Validated with `check-jsonschema --builtin-schema vendor.dependabot`
