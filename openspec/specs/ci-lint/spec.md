# ci-lint Specification

## Purpose

How the role is linted in CI: ansible-lint at the production profile, with pinned tools, on the cluster's self-hosted runners, and without depending on Ansible Galaxy being up.

## Requirements

### Requirement: The role is linted in CI without Ansible Galaxy
The `build` job (check name `Ansible Lint`) SHALL run on every push and pull request, install the
`ansible-core` and `ansible-lint` versions pinned in `requirements.txt`, and run
`ansible-lint --offline` at the profile set in `.ansible-lint`. It SHALL NOT contact Ansible Galaxy.

#### Scenario: Pull request is linted
- **WHEN** a pull request is opened or updated
- **THEN** the `Ansible Lint` check runs `ansible-lint --offline` with the pinned versions and its
  result decides the check

#### Scenario: Galaxy is unavailable
- **WHEN** Ansible Galaxy answers with an error
- **THEN** the `Ansible Lint` check still runs the lint and its result does not depend on Galaxy

### Requirement: CI jobs run on the cluster runners
Every job of the repository's workflows SHALL run on the cluster's self-hosted runners
(`runs-on: yakir`), and `.github/actionlint.yaml` SHALL declare the `yakir` label.

#### Scenario: A job starts
- **WHEN** any workflow job of the repository starts
- **THEN** it runs on a runner of the `yakir-ansible-role-repos` scale set, not on a GitHub-hosted
  runner
