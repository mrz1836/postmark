# GitHub Workflows

All GitHub Actions workflows in this repository are powered by modular configuration files – your one-stop shop for tweaking CI/CD behavior without touching a single YAML file!

<br>

## The Workflow Control Center

**Configuration Files:**
- **[`.github/env/`](../env/README.md)** – Modular environment configuration split into domain-specific files loaded in numeric order

These configuration files control everything from:
- **Go version matrix** (test on multiple versions or just one)
- **Runner selection** (Ubuntu or macOS, your wallet decides), with an optional separate runner for releases (`RELEASE_RUNNER`)
- **Release publishing** (on by default; `ENABLE_RELEASE=false` runs every check on a `v*` tag but skips the release job, for a repository that publishes its releases with its own workflow)
- **Feature toggles** (coverage, fuzzing, linting, race detection, benchmarks, the opt-in Redis and PostgreSQL services, and opt-in contract checks: migration lint and apply checks, the OpenAPI breaking-change check and lint, and the generated-code drift check)
- **Security tool versions** (gitleaks, nancy, govulncheck)
- **Auto-merge behaviors** (how aggressive should the bots be?)
- **PR management rules** (size labels, auto-assignment, welcome messages)

<br>

## Workflows

| Workflow | Description |
|----------|-------------|
| [auto-merge-on-approval.yml](../workflows/auto-merge-on-approval.yml) | Automatically merges PRs after approval and all required checks, following strict rules. Runs from the default branch via `workflow_run` of the trigger. |
| [auto-merge-trigger.yml](../workflows/auto-merge-trigger.yml) | Permission-less `pull_request`/`pull_request_review` entry point (no secrets, no checkout). It wakes up auto-merge-on-approval on reviews and PR changes, dependabot-auto-merge on new or updated Dependabot PRs, and PR management for fork PRs. |
| [codeql-analysis.yml](../workflows/codeql-analysis.yml) | Analyzes code for security vulnerabilities using [GitHub CodeQL](https://codeql.github.com/). |
| [dependabot-auto-merge.yml](../workflows/dependabot-auto-merge.yml) | Automatically merges [Dependabot](https://github.com/dependabot) PRs that meet all requirements. Runs from the default branch via `workflow_run` of the trigger, verifies the PR and its commits through the API, and reads Dependabot's metadata from the verified commit. |
| [fortress.yml](../workflows/fortress.yml) | Runs the GoFortress security and testing workflow, including linting, testing, releasing, and vulnerability checks. |
| [pull-request-management.yml](../workflows/pull-request-management.yml) | Labels PRs by branch prefix, assigns a default user if none is assigned, and welcomes new contributors with a comment. Same-repo PRs run on `pull_request`; fork PRs run from the default branch via `workflow_run` of the trigger. |
| [scorecard.yml](../workflows/scorecard.yml) | Runs [OpenSSF](https://openssf.org/) Scorecard to assess supply chain security. |
| [stale-check.yml](../workflows/stale-check.yml) | Warns about (and optionally closes) inactive issues and PRs on a schedule or manual trigger. |
| [sync-labels.yml](../workflows/sync-labels.yml) | Keeps GitHub labels in sync with the declarative manifest at [`.github/labels.yml`](../labels.yml). |

The two auto-merge workflows approve and merge with a GitHub App instead of a personal access token. None of these workflows use `pull_request_target`. See **[Auto-merge with a GitHub App](auto-merge-github-app.md)** for how they are triggered and for the one-time setup.

<br>

## Contract Checks

[`fortress-contract-checks.yml`](../workflows/fortress-contract-checks.yml) is the reusable workflow behind the `🧾 Contract Checks` job of `fortress.yml`. It runs the opt-in checks that guard a repository's contracts: its database migrations, its OpenAPI specs, and its committed generated code. Each check is a MAGE-X built-in (v1.32.0 or newer) that writes its own annotations and step summary; the workflow only prepares the runner and calls `magex`.

The job runs after `setup` and `warm-cache`, and only when at least one of its switches is on. With all of them off it is skipped and nothing else in the pipeline changes. A failure fails `🎯 All Tests Passed`, and a skip passes. The release job does not wait for it, by design: the pull request and the default-branch push have already run the checks (the guide explains how to change that).

| Job | Switches | Runs | Tool cache |
|-----|----------|------|------------|
| `migrations-lint` (🧾 Migration Lint) | `ENABLE_MIGRATION_LINT` | `magex migrations:lint` (squawk); on a tag push, only a notice that the lint is skipped, since a new tag has no comparison base | squawk, keyed on its version and five SHA-256 digests |
| `migrations-apply` (🐘 Migration Apply Check) | `ENABLE_MIGRATION_APPLY_CHECK` | A PostgreSQL service from `20-postgres.env`, `magex postgres:setup`, then `magex migrations:apply` (fresh run, upgrade from the latest release tag, schema comparison); 45-minute limit for the three runs of the command | None (no pinned tools) |
| `openapi` (📜 OpenAPI Checks) | `ENABLE_OPENAPI_BREAKING_CHECK`, `ENABLE_OPENAPI_LINT` | `magex openapi:breaking`; `magex openapi:changelog` whenever the breaking check ran, also after it failed; `magex openapi:lint`, also after a failed breaking check | oasdiff and vacuum, keyed on their versions, `GO_PRIMARY_VERSION`, and both switches |
| `generated-code` (🧬 Generated Code Check) | `ENABLE_GENERATED_CODE_CHECK` | `magex generate:check` | The `MAGE_X_GENERATE_TOOLS` generators, keyed on the list and `GO_PRIMARY_VERSION` (only when the list is set) |

Every job:

- runs on `PRIMARY_RUNNER` (`migrations-apply` needs a Linux runner for its service container), with `contents: read` permission only and no secrets, so it is safe on fork pull requests;
- checks out the full history and tags (`fetch-depth: 0`, `persist-credentials: false`), parses the env JSON, and sets up Go and MAGE-X;
- runs `magex` from the repository root, where it loads `.github/env/*.env` itself, so no setting is passed through the workflow (only the service container's id, `MAGE_X_POSTGRES_CONTAINER`, listed in `MAGE_X_ENV_PRESERVE` so no env file can replace it);
- restores the MAGE-X tool cache ([`cache-magex-tools`](../actions/cache-magex-tools/action.yml)) before the checks and saves it after them, also when a check failed, but not after a cancellation or an exact cache hit. Every key also covers the runner OS and architecture and `MAGE_X_VERSION`; MAGE-X checks each cached tool (its pinned SHA-256, or the build info of a go-installed tool) before it runs it.

The "Configure Contract Checks" step of [`fortress-setup-config.yml`](../workflows/fortress-setup-config.yml) validates the switches and fails early on a MAGE-X release older than v1.32.0, an apply check without `MAGE_X_MIGRATE_COMMAND`, or an apply check on a macOS or Windows `PRIMARY_RUNNER`. The "Configure PostgreSQL Service" step validates the `MAGE_X_POSTGRES_*` settings the apply check's service uses. To add a check, add its switch to that step, an input and a job of the same shape to the workflow, and pass the switch from the `contract-checks` job in `fortress.yml`.

See the **[Database and Contract Checks guide](database-checks.md)** for what each check does, its pass, fail, and skip rules, every setting, and how to run the same commands locally.

<br>

---

[← Back to README](../../README.md)
