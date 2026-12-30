## Context

`.github/workflows/ansible-lint.yml` uses `ansible/ansible-lint-action@v6.16.0` on `ubuntu-latest`.
The action installs ansible-lint and lets it resolve collections through `ansible-galaxy`, which
needs `galaxy.ansible.com`, down for days. The role (`tasks/main.yml`) uses only
`ansible.builtin.file` and `ansible.builtin.git`. `.ansible-lint` sets `profile: production`. The
cluster runners use GitHub's stock runner image: git, curl and sudo, no python3.

## Goals / Non-Goals

**Goals:** a green check means ansible-lint ran and passed at the `production` profile; Galaxy
outages do not affect it; CI and local runs use one command; every job on `yakir`.

**Non-Goals:** a collection install path (nothing to install today); caching pip between runs;
changing the role.

## Decisions

- **Run the tools directly, not through the action.** `pip install -r requirements.txt` gives the
  same `ansible-core`/`ansible-lint` pair as a local venv, and `ansible-lint --offline` skips every
  Galaxy lookup. Alternative kept out: keeping the action with offline forced through config — two
  code paths, and an unpinned action tag.
- **No collections script.** Only `ansible.builtin` modules are used, so there is no
  `requirements.yml` to install (KISS). If a non-builtin module is added later, the change that adds
  it brings a pinned `requirements.yml` and an install step with a Galaxy-independent fallback.
- **Runners.** `runs-on: yakir`, python 3.13 from `actions/setup-python` pinned by SHA, checkout
  pinned by SHA with `persist-credentials: false`, `permissions: contents: read`,
  `timeout-minutes: 15`. The job and check names (`build`, `Ansible Lint`) stay.
- **OpenSpec archive workflow copied verbatim** from the shared settings, so later updates apply as
  a plain copy.

## Risks / Trade-offs

- [PyPI unreachable] → the job fails red, which is right: nothing was linted.
- [pip resolves unpinned transitive dependencies] → same as the action did; the two direct tools are
  pinned.
- [`OPENSPEC_ARCHIVE_TOKEN` missing] → the archive workflow falls back to `github.token`, whose PR
  does not trigger the required checks; the owner adds the secret.

## Follow-ups

- **Dependabot.** Weekly updates for GitHub Actions, the pip-pinned lint tools and every other supported manifest; Galaxy collections have no Dependabot ecosystem, so they stay manual (with their fallback line).
