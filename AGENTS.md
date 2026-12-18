# renovate-cicd-components

GitLab CI/CD components that run Renovate (self-hosted) and validate/test Renovate presets.

- [README.md](README.md): usage and inputs for every component.
- [tests/README.md](tests/README.md): how the bats tests for the template shell logic work.

## Layout

- `templates/runner.yml`, `runner-autoscale.yml`: Renovate runner components (the autoscale one generates a child pipeline per group).
- `templates/config-validate.yml`: `Validate Config` (`renovate-config-validator`) and `Unit-Test Config` (regex custom manager tests via [`@m13t/renovate-validator`](https://github.com/m13tLabs/renovate-validator), JUnit report).
- `templates/user-migrator.yml`: bot user migration job.
- `templates/shared/renovate.yml`: hidden jobs (`.renovate`, `.renovate_schedule`, `.renovate-config-validate`) shared by the components.
- `tests/*.bats` + `tests/helpers/`: unit tests for shell blocks inside the templates.
- `tests/cases/*.json`: fixtures for the custom managers in `renovate.json5` (run by `Unit-Test Config`).
- `renovate.json5`: this project's own Renovate config; the pipeline validates and tests it through its own `config-validate` component.

## Commands

- `bats --print-output-on-failure tests/`: template shell tests (needs `bats-core`, `jq`).
- `node <renovate-validator>/bin/renovate-validator.mjs test -c renovate.json5 -t tests/cases`: run the custom manager fixtures locally (needs `renovate-validator` >= 0.3.0 for `.json5`; add `--validate` if `renovate-config-validator` is installed).

## Rules

- Template inputs are `spec:` inputs interpolated with `$[[ inputs.x ]]`; keep every input documented in the README table and give it a default.
- The Renovate image has `node`, `curl`, `tar`, `git` but **no npm/npx**: don't use them in jobs running in `$RENOVATE_IMAGE`.
- Version pins (Renovate, validator) carry a `# renovate: datasource=... depName=...` comment so the YAML custom managers update them; keep that comment directly above the value.
- When changing a `customManagers` entry in `renovate.json5`, add or update a fixture in `tests/cases/` (one fixture file per manager, `manager` is a regex on the manager's unique `description`).
- GitLab CI variables must be strings; wrap array inputs (see `RENOVATE_IGNORE_REPOSITORIES`).
- Changelog and releases are generated with git-cliff (`cliff.toml`): use conventional commits (`feat(scope): ...`, `fix: ...`, `chore: ...`). Don't edit `CHANGELOG.md` by hand.
