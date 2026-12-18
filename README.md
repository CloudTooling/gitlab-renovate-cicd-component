# Renovate

Setup Renovate Runner within Gitlab:

```yaml
include:
  - component: $CI_SERVER_FQDN/$CI_PROJECT_PATH/runner@<VERSION>

stages: [build, test, run]
```

To improve scaling in bigger project use

```yaml
include:
  - component: $CI_SERVER_FQDN/$CI_PROJECT_PATH/runner-autoscale@<VERSION>

stages: [build, test, run]
```

This template reads groups of Renovate Gitlab User and builds the checks dynamic:

![](docs/images/gitlab-autoscaler-I.png)

For each group the last leaf is used and then the check iterates the projects in each group to reduce overall runtime via parallel runs:

![](docs/images/gitlab-autoscaler-II.png)

## Restricting the schedule

By default the Renovate checks run for every pipeline schedule. If the project
has several schedules, use `schedule_description` to only run the checks for
the matching ones. The value is a regex (RE2) matched against the full schedule
description:

```yaml
include:
  - component: $CI_SERVER_FQDN/$CI_PROJECT_PATH/runner-autoscale@<VERSION>
    inputs:
      # exact name
      schedule_description: 'Renovate nightly'
      # or any schedule starting with "Renovate"
      # schedule_description: 'Renovate.*'
```

Escape regex special characters such as `(`, `)`, `.` or `/` in the
description, e.g. `Renovate \(nightly\)`. This requires GitLab 17.8 or newer
(`CI_PIPELINE_SCHEDULE_DESCRIPTION`); on older versions only the default `.*`
matches.

## Customizing the child pipeline

The checks run in a generated child pipeline, which does not inherit jobs or
includes from your project. Use `child_include` to add includes to the child
pipeline and `child_extends` to let the `check` job extend hidden jobs from
them, e.g. for a shared proxy setup:

```yaml
include:
  - component: $CI_SERVER_FQDN/$CI_PROJECT_PATH/runner-autoscale@<VERSION>
    inputs:
      child_include:
        - project: "common/helpers"
          ref: main
          file: ".gitlab-ci/include.yml"
      child_extends:
        - .prepare_env
      before_script:
        - echo "Running Renovate for $GROUP"

stages: [build, test, run]
```

This generates the following child pipeline:

```yaml
include: [{"project":"common/gitlab-ci/helpers","ref":"main","file":".gitlab-ci/include.yml"}]
stages:
  - run
check:
  stage: run
  parallel:
    matrix:
      - GROUP: [group-a, group-b]
  # ...
  extends: [".proxy_setup"]
  before_script:
    - echo "Running Renovate for $GROUP"
  script:
    - renovate
```

Both inputs default to `[]`, in which case the keys are omitted. Projects
referenced via `child_include` must be readable by the user triggering the
pipeline.


## Configuration

Add a `config.js` in the project. e.g:

```js
module.exports = {
  token: process.env.GITHUB_COM_TOKEN,
  hostRules: [
    {
      hostType: 'maven',
      matchHost: process.env.CI_SERVER_HOST,
      token: process.env.RENOVATE_TOKEN,
    },
    // add GHCR Docker Registry if needed
    {
      hostType: 'docker',
      matchHost: 'ghcr.io',
      username: process.env.GITHUB_COM_USER,
      password: process.env.GITHUB_COM_TOKEN,
    },
    {
      hostType: 'docker',
      matchHost: process.env.CI_REGISTRY,
      username: 'ci',
      password: process.env.RENOVATE_TOKEN,
    },
  ],
  registryAliases:{
    "$CI_REGISTRY": process.env.CI_REGISTRY,
    "$CI_SERVER_FQDN": process.env.CI_SERVER_FQDN,
    "$CI_SERVER_HOST": process.env.CI_SERVER_FQDN
  },
  forkProcessing: 'enabled',
  platformAutomerge: true,
  autodiscover: true,
  allowScripts: true,
  exposeAllEnv: true,
  persistRepoData: true
};
```

Add the following Tokens as CI/CD:

* `RENOVATE_TOKEN` - Gitlab PAT for Renovate user, can be omitted with Service Accounts, see [##Setup](setup).
* `GITHUB_COM_TOKEN` - Github access token to omit api rate limit errors

For hosted npm, e.g. nexus use this:

```js
module.exports = {
  // Configure npm registries
  npmrc: `
registry="https://<nexus-host>/repository/npm-group/"
@<private-group>:registry="https://<nexus-host>/repository/npm-private"
`,
...
```

If you want to customize `Dry Run` just overwrite:

```
include:
  - component: $CI_SERVER_FQDN/components/renovate/runner-template@<VERSION>

stages: [test, deploy]

Dry Run:
  variables:
    # limit dry run to a filter
    RENOVATE_AUTODISCOVER_FILTER: '...'
```

## Global ignore list

Repositories that must never be updated (e.g. forks of GitLab components
synced from gitlab.com) can be listed once via `ignore_repositories` in
`runner` and `runner-autoscale`. Entries are paths or globs and are applied as
negated `autodiscoverFilter` entries (`!group/repo`):

```yaml
include:
  - component: $CI_SERVER_FQDN/components/renovate/runner-template@<VERSION>
    inputs:
      ignore_repositories:
        - my-group/forks/*
        - my-group/some-synced-component
```

Note: `RENOVATE_AUTODISCOVER_FILTER` set on a job (e.g. the `Dry Run`
example above) is kept as the base filter in `runner`; in `runner-autoscale`
the per-group filter is generated.

## Validating and testing presets

The `config-validate` component validates Renovate presets with
`renovate-config-validator` and unit-tests regex custom managers against
fixtures with [renovate-validator](https://github.com/m13tlabs/renovate-validator):

```yaml
include:
  - component: $CI_SERVER_FQDN/$CI_PROJECT_PATH/config-validate@<VERSION>
    inputs:
      renovate_presets: 'default.json renovate.json5'
      test_config: default.json
      test_cases: tests/cases
```

- `Validate Config` runs when a `*.json` or `*.json5` file changes.
- `Unit-Test Config` runs `renovate-validator test --validate` against the
  fixtures in `test_cases` (a file or a directory of `*.json`, see the
  validator's README for the fixture format). It is skipped when `test_config`
  or `test_cases` does not exist, and runs on changes to `*.json`, `*.json5` or
  the fixtures.
- Results are published as a JUnit report (`junit_report`, default
  `reports/renovate-validator.xml`) and show up in the pipeline's *Tests* tab.
- A failing test case or an invalid config fails the job.

| Input | Default | Description |
|---|---|---|
| `run_unit_tests` | `true` | set to `false` to disable the unit-test job |
| `test_config` | `default.json` | preset containing the `customManagers` |
| `test_cases` | `tests/cases` | fixture file or directory |
| `junit_report` | `reports/renovate-validator.xml` | JUnit XML output path |
| `validator_package` | `@m13t/renovate-validator` | npm package to run |
| `validator_version` | `0.2.0` | package version (kept current by Renovate) |

## Migrating the bot user

Renovate's GitLab platform locates its *Dependency Dashboard* by scanning only
issues **created by the currently authenticated user**. When the bot user
changes — a username change, or an access-token rotation that spawns a
brand-new service-account user — the new user cannot see the old dashboard, so
Renovate opens a fresh (empty) one and the previous dashboard is orphaned. The
result is duplicate dashboards across your projects, and the manual checkbox
state / notes on the original are lost.

The `user-migrator` component adds a manual job that **clones** the orphaned
dashboard onto the current bot (so its checkbox state and history survive) and
then closes the old copies:

```yaml
include:
  - component: $CI_SERVER_FQDN/$CI_PROJECT_PATH/user-migrator@<VERSION>
    inputs:
      # group id or full path to scan (incl. subgroups)
      group: my-group
      # flip to true once the dry-run output looks right
      execute: false

stages: [run]
```

Per project:

* if the current bot **already owns** a dashboard, the orphaned copies are just
  closed;
* if it **does not**, the newest orphan is cloned via the GitLab issue clone API
  (which authors the copy as the caller = the current bot), then the old copies
  are closed. This makes closing the last dashboard safe, so `force_close_all`
  is not needed. Set `clone: false` to go back to close-only behaviour.

The job is a **dry-run by default** and prints exactly what it would clone and
close; set `execute: true` to act.

`keep_author` defaults to the username the token authenticates as — usually
correct, so you rarely need to set it. Pass it explicitly to name the current
bot, or pass `close_author` with a comma-separated list of the old bot
username(s) to close instead. The token is read from the CI/CD variable named by
`token_variable` (default `RENOVATE_TOKEN`) and must belong to the current bot
with `api` scope. Use `scope: projects` with `projects: a/b,c/d` or
`scope: all-membership` to change how target projects are discovered.
Instead of `keep_author` you can pass `close_author` with a comma-separated list
of the old bot username(s) to close explicitly. The token used is read from the
CI/CD variable named by `token_variable` (default `RENOVATE_TOKEN`) and must
belong to the current bot with `api` scope. Use `scope: projects` with
`projects: a/b,c/d` or `scope: all-membership` to change how target projects are
discovered.
## Issues

https://github.com/CloudTooling/gitlab-renovate-cicd-component/issues

## Setup

If your Gitlab license allows creation of service accounts you can run the manual job `Setup Renovate`.
Just add the desired group id where the service account should be created via `variables`:

```yaml
    SERVICEACCOUNT_GROUP_ID: ...
```

By default the `$CI_JOB_TOKEN` is used. To adjust assign to variable `$GITLAB_TOKEN`:

```yaml
Setup Renovate:
  variables:
    SERVICEACCOUNT_GROUP_ID: ...
    GITLAB_TOKEN: $CI_JOB_TOKEN
```

Then run the manual job:

![](docs/images/renovate-service-account-setup.png)

Then check the job output. It should look like this:

```bash
Login to GitLab CLI (gitlab.com)...
WARNING: One of GITLAB_TOKEN, GITLAB_ACCESS_TOKEN, OAUTH_TOKEN environment variables is set. If you don't want to use it for glab, unset it.
Creating service account gitlab_renovate_bot in group 117849439 ...
Created service account with id 31667576
Setting CI/CD variable in project
Created variable RENOVATE_TOKEN for cloudtooling/renovate with scope *.
```

On default it adds a CI/CD variable `RENOVATE_TOKEN` in the current Gitlab Job which is used by the CI/CD component. You can use this Account to add project to renovate.