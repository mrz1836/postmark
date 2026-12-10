# Database and Contract Checks

GoFortress has four opt-in features for Go services that use PostgreSQL, publish an OpenAPI contract, or commit generated code. Each is off by default and is turned on with one line in `.github/env/90-project.env`.

| Feature                | Switches                                                         | What runs                                                                                     | CI job                                                       |
|------------------------|------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| PostgreSQL service     | `ENABLE_POSTGRES_SERVICE`                                        | A disposable PostgreSQL server for the tests and benchmarks                                   | test-matrix and benchmark jobs                               |
| Migration checks       | `ENABLE_MIGRATION_LINT`, `ENABLE_MIGRATION_APPLY_CHECK`          | squawk lint of the migrations; fresh and upgrade apply runs with a schema comparison          | contract-checks: `migrations-lint`, `migrations-apply`       |
| OpenAPI checks         | `ENABLE_OPENAPI_BREAKING_CHECK`, `ENABLE_OPENAPI_LINT`           | oasdiff breaking-change check and changelog; vacuum lint                                      | contract-checks: `openapi`                                   |
| Generated code check   | `ENABLE_GENERATED_CODE_CHECK`                                    | Regenerates the code and fails when anything changes                                          | contract-checks: `generated-code`                            |

The logic of every check lives in a [MAGE-X](https://github.com/mrz1836/mage-x) built-in command. The workflows only prepare the runner (service container, Go, MAGE-X, tool cache) and call `magex`. Because `magex` reads the same `.github/env/*.env` files at startup, the same commands run locally with the same settings.

<br>

## Contents

- [Requirements](#requirements)
- [Enabling a check](#enabling-a-check)
- [How the checks fit into a run](#how-the-checks-fit-into-a-run)
- [PostgreSQL service](#postgresql-service)
- [Migration checks](#migration-checks)
- [Writing a migrate command](#writing-a-migrate-command)
- [OpenAPI checks](#openapi-checks)
- [Generated code check](#generated-code-check)
- [Pass, fail, and skip semantics](#pass-fail-and-skip-semantics)
- [Security model](#security-model)
- [Troubleshooting](#troubleshooting)
- [Settings reference](#settings-reference)

<br>

## Requirements

- **MAGE-X v1.32.0 or newer** (`MAGE_X_VERSION` in `10-mage-x.env`, or an override in `90-project.env`). Setup fails early, with a message naming the commands, when any of these features is on with an older release. Local builds (`MAGE_X_USE_LOCAL=true`) are not checked.
- **A Linux runner** for the PostgreSQL service and the migration apply check, because GitHub runs service containers only on Linux. The other checks run on Linux or macOS runners.
- **PostgreSQL 13 or newer** for the migration apply check, which drops its scratch databases with `DROP DATABASE ... WITH (FORCE)`. The default image is PostgreSQL 18.
- **The four env files**: [`20-postgres.env`](../env/20-postgres.env), [`10-migrations.env`](../env/10-migrations.env), [`10-openapi.env`](../env/10-openapi.env), and [`10-generate.env`](../env/10-generate.env). They hold the defaults and document every setting. A repository that has not synced them reads every switch as off.

<br>

## Enabling a check

Add the switches you need to `.github/env/90-project.env`. Each feature is independent:

```bash
# .github/env/90-project.env
ENABLE_POSTGRES_SERVICE=true                    # PostgreSQL for the tests and benchmarks
ENABLE_MIGRATION_LINT=true                      # squawk on the changed migrations
ENABLE_MIGRATION_APPLY_CHECK=true               # fresh + upgrade apply runs and a schema comparison
# Required by the apply check
MAGE_X_MIGRATE_COMMAND='go run ./cmd/migrate'
ENABLE_OPENAPI_BREAKING_CHECK=true              # oasdiff against the pull request base, plus the changelog
ENABLE_OPENAPI_LINT=true                        # vacuum
ENABLE_GENERATED_CODE_CHECK=true                # magex generate, then fail on any change
```

Override other settings in the same file rather than editing the four synced files, which are replaced on every sync. Every setting is listed in the [settings reference](#settings-reference).

**Switch values** are `true` or `false`; any other value fails setup. An unset switch is off.

**Quoting.** The env files are sourced by bash in CI (`set -u`, so an unset variable is an error) and read by `magex` at startup:

| Form          | Example                                                                     | Use it for                                                                          |
|---------------|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| Unquoted      | `MAGE_X_MIGRATION_PATHS=db/migrations/*.up.sql`                             | Values without spaces or `$`                                                        |
| Double quotes | `MAGE_X_POSTGRES_INITDB_ARGS="--locale=C --encoding=UTF8"`                  | Other values with spaces; bash and `magex` expand `$` references in them            |
| Single quotes | `MAGE_X_MIGRATE_COMMAND='migrate -path db/migrations -database ${DATABASE_URL} up'` | Command values (`MAGE_X_MIGRATE_COMMAND`, `MAGE_X_GENERATE_COMMAND`), as MAGE-X recommends, and any value with a `$NAME` or `${NAME}` reference that the command resolves when it runs |

Put comments on their own line. Never follow a quoted value with a `# comment`, so bash and the `magex` env loader always read the value the same way.

**Setup validates the configuration** before any job starts. It fails when:

- a switch is not `true` or `false`;
- a feature is on with a MAGE-X release older than v1.32.0;
- the apply check is on without `MAGE_X_MIGRATE_COMMAND`, or with a macOS or Windows `PRIMARY_RUNNER`;
- a job starts PostgreSQL (`ENABLE_POSTGRES_SERVICE` or `ENABLE_MIGRATION_APPLY_CHECK` is on) and a PostgreSQL setting is invalid by the rules `magex` applies: the image reference, a database or user name (letters, digits, `_`, and `-`, at most 63 characters), the port, an extension name (at most 63 characters), a URL variable name that `magex` reserves (such as `PATH`, `GOFLAGS`, or `MAGE_X_*`), health retries (1-1000), a health interval or timeout (whole seconds or a Go duration, 1ms to 86400s), or a control character in any value;
- the PostgreSQL service is on and its host port is also the one the test jobs publish for Redis (`REDIS_PORT`, or 9999 for the placeholder while Redis is off).

When no job starts PostgreSQL, an invalid PostgreSQL setting only produces a warning, and setup uses the default in its place: `magex` reads these files locally too, so a repository that only uses `magex postgres:up` is not blocked. Setup also warns when `MAGE_X_POSTGRES_IMAGE` has no `@sha256:` digest, and when the PostgreSQL service is on while an env file defines the URL variable (see [Troubleshooting](#database_url-points-at-the-wrong-database)).

<br>

## How the checks fit into a run

- The **PostgreSQL service** is part of the test-matrix (`test-go`) and benchmark (`benchmark-go`) jobs. The coverage and fuzz jobs do not get it.
- The **contract checks** run in [`fortress-contract-checks.yml`](../workflows/fortress-contract-checks.yml), called by the `contract-checks` job (`🧾 Contract Checks`) of `fortress.yml` after `setup` and `warm-cache`. That job runs only when at least one contract switch is on; with all of them off it is skipped and no other job changes. Inside it, each feature is its own job, gated on its own switches (the two OpenAPI checks share the `openapi` job).
- A failed contract check fails `🎯 All Tests Passed`; a skipped one passes.
- **The release job does not wait for the contract checks, by design.** A release is a tag on a commit whose pull request and default-branch push already ran them, and a tag push has no comparison base: the migration lint is skipped there, and the `pr-base` breaking-change check passes with a warning. A red contract check on a tag run therefore shows in the status check without holding the release back. To make releases wait for them, add `contract-checks` to the `needs` of the `release` job in `fortress.yml`, and to its `if` condition the requirement that `needs.contract-checks.result` is `success` or `skipped`.
- The setup job's summary lists every switch in its Feature Flags table, and the completion report lists the contract-checks job when it ran.
- A pull request that changes only Markdown files or files under `docs/` skips the whole pipeline, these checks included.

<br>

## PostgreSQL service

### In CI

With `ENABLE_POSTGRES_SERVICE=true`, the `test-go` and `benchmark-go` jobs declare a `postgres` service container:

- the image from `MAGE_X_POSTGRES_IMAGE` (pinned by tag and digest, by default);
- `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, and `POSTGRES_INITDB_ARGS` from the settings;
- a `pg_isready -h 127.0.0.1` health check over TCP, with the configured interval, timeout, and retries (whole seconds or Go durations, passed to Docker with a unit);
- the data directory on tmpfs (`/var/lib/postgresql`), so nothing is written to disk;
- the host port `MAGE_X_POSTGRES_PORT` mapped to the container's 5432.

A **Setup PostgreSQL Service** step then runs `magex postgres:setup` with the service container's id in `MAGE_X_POSTGRES_CONTAINER`, listed in `MAGE_X_ENV_PRESERVE` so no env file can replace it. Every other setting `magex` reads from `.github/env` itself. It waits until the server accepts TCP connections (`pg_isready` in the container, then a probe of `127.0.0.1:<port>` from the runner), creates `MAGE_X_POSTGRES_EXTENSIONS`, runs the `MAGE_X_POSTGRES_INIT_SQL` files with `psql` in the container (`ON_ERROR_STOP=1`), and exports the connection URL to the later steps through `GITHUB_ENV`:

```bash
DATABASE_URL=postgres://test:test@127.0.0.1:5432/test?sslmode=disable
```

The variable name comes from `MAGE_X_POSTGRES_URL_ENV`. With the service off, the jobs run only an idle busybox placeholder, pinned by tag and digest (the same one the Redis slot uses while Redis is off), in the service slot, and no PostgreSQL step runs.

### Locally

```bash
magex postgres:test                     # start PostgreSQL, run magex test with the URL set, remove the container
magex postgres:test target=test:race    # any test or test:<name> target; other arguments go to the target
magex postgres:test keep=true           # leave the container running afterwards

eval "$(magex postgres:up)"             # a longer session: start it and export DATABASE_URL in this shell
go test -count=1 ./internal/store/...
magex postgres:down                     # remove the container
```

`magex postgres:up` needs Docker. Its container is named `magex-pg-<hash of the repository path>`, publishes PostgreSQL on `127.0.0.1` only, and keeps its data on tmpfs. It is reused while it runs with the same settings (the init SQL is not run again) and recreated when a setting or an init SQL file changes. `postgres:down` removes only a container `magex` created. The `eval` form needs a POSIX shell; don't add `-v` to it, which prints a banner on stdout.

**Concurrent runs.** `postgres:up`, `postgres:down`, the cleanup of `postgres:test`, and `postgres:setup` without `MAGE_X_POSTGRES_CONTAINER` take a lock file named after the container (under `<user cache dir>/magex/locks/`), so runs in one checkout take turns. A second run waits, up to 15 minutes, while the first creates the container and finishes its setup, init SQL included, and then reuses it. The first run marks a finished setup with a `<name>.ready` file next to the lock; a container whose setup never finished (its run was killed) is replaced instead of reused.

Two concurrent `postgres:test` runs in one checkout share one container, and the run that created it removes it when its own tests finish, possibly while the other run's tests still use it. Pass `keep=true` to such runs, or use separate checkouts (each gets its own container).

### Writing tests for it

- Read the URL from `DATABASE_URL` (or the name in `MAGE_X_POSTGRES_URL_ENV`) and skip when it is unset, so the tests still pass with the service off and in jobs without it:

  ```go
  dsn := os.Getenv("DATABASE_URL")
  if dsn == "" {
      t.Skip("DATABASE_URL not set; run magex postgres:test or enable ENABLE_POSTGRES_SERVICE")
  }
  ```

- Disable Go's test cache for database tests (see [Troubleshooting](#tests-pass-without-touching-the-database)).
- `go test` runs packages in parallel against the one database, so keep packages from interfering: give each its own schema or tables, or roll back a transaction per test.
- Build the schema in `TestMain` with your migration code, or list schema files in `MAGE_X_POSTGRES_INIT_SQL`.

<br>

## Migration checks

### Migration lint

Turn it on with `ENABLE_MIGRATION_LINT=true` and point `MAGE_X_MIGRATION_PATHS` at your migrations (`db/migrations/**/*.sql` by default). With golang-migrate style `*.up.sql` and `*.down.sql` pairs, lint the up migrations only: `MAGE_X_MIGRATION_PATHS=db/migrations/*.up.sql`.

In CI the `migrations-lint` job (`🧾 Migration Lint`) runs `magex migrations:lint`, which:

1. Expands `MAGE_X_MIGRATION_PATHS`. Globs that match no file are a configuration error, so a wrong path fails instead of passing silently. Globs treat `\` as a directory separator, like `/`, so a file whose name contains a backslash is never matched (rename it), and nothing inside `.git` is ever matched.
2. Picks the files added or modified since the comparison base (deleted files are ignored; a renamed file counts as added). The base is the pull request's base branch, or the commit before a push; `MAGE_X_BASE_REF` overrides both. With a base and no changed migration, the check passes with a notice. It lints every file, and says why, when there is no base (for example, a push that created a branch) or when `MAGE_X_MIGRATION_LINT_CHANGED_ONLY=false`.
3. Runs squawk at the pinned version, downloaded over HTTPS and verified against the pinned SHA-256 digest for the runner's platform, with `--pg-version` from `MAGE_X_SQUAWK_PG_VERSION`, `pg_version` in the squawk config, or the `MAGE_X_POSTGRES_IMAGE` tag.
4. Reports each violation as `file:line:col: error: [squawk/<rule>] message`, as an error annotation titled `squawk/<rule>` on that line, and as a row in the job summary. Any violation fails the check.

**Tag pushes skip the lint**, with a notice in the log and the job summary. A push that creates a tag has no comparison base: its "before" commit is all zeros, and `actions/checkout` sets no `origin/HEAD`. The lint would therefore check every migration, including ones that shipped before it was enabled. The pull request and the default-branch push that brought a release's migrations in have already linted them.

Tune the rules in `.squawk.toml` at the repository root (or the file in `MAGE_X_SQUAWK_CONFIG`):

```toml
# .squawk.toml
excluded_rules = ["prefer-robust-stmts"]
excluded_paths = ["db/migrations/0001_init.up.sql"]  # shipped before the lint was enabled
assume_in_transaction = true                         # the migration tool wraps each file in a transaction
```

Locally:

```bash
magex migrations:lint                               # migrations committed since the default branch
magex migrations:lint all=true                      # every migration
MAGE_X_BASE_REF=origin/main magex migrations:lint   # an explicit base
```

Only commits are compared, so commit a new migration (or use `all=true`) before linting it locally.

### Migration apply check

Turn it on with `ENABLE_MIGRATION_APPLY_CHECK=true` and set `MAGE_X_MIGRATE_COMMAND` (see [Writing a migrate command](#writing-a-migrate-command)).

In CI the `migrations-apply` job (`🐘 Migration Apply Check`) starts a PostgreSQL service from the `20-postgres.env` settings (whether or not `ENABLE_POSTGRES_SERVICE` is on), runs `magex postgres:setup`, then `magex migrations:apply`, which works in three phases:

1. **fresh**: recreates the `magex_migrate_fresh` database, runs the command with that database's URL in `DATABASE_URL`, and checks that the database now has more tables than it had when it was created, which proves the command used the URL.
2. **upgrade**: checks the starting release out into a temporary git worktree, recreates `magex_migrate_upgrade`, runs the command there (the released schema), and checks that this created tables; then it runs the command again in the repository (this commit's new migrations on top) and checks again. This catches a new migration that only works on an empty database. The starting point is `MAGE_X_MIGRATE_BASE_REF`, else the highest `vX.Y.Z` tag reachable from the comparison base (or from `HEAD` without one). Prerelease tags and a tag on `HEAD` itself (a release build) are ignored. Without a starting point the phase is skipped with the notice `no release tag found; skipping upgrade check` (a warning in a shallow clone, which usually lacks the history). A release that has no migrations yet (the module directory does not exist there, or `MAGE_X_MIGRATION_PATHS` matches nothing there) is skipped with a notice naming the tag. It does not run when the fresh phase failed.
3. **schema comparison**: runs `pg_dump --schema-only --no-owner --no-privileges` on both databases in the service container, drops comments, `SET` lines, and blank lines, and fails with a unified diff (up to 200 lines) when the schemas differ. Migration tools skip the versions they already applied, so an edit to a released migration reaches the fresh database but not the upgraded one; this phase catches it, along with migrations that end up applied in a different order. It compares structure only, not rows, runs only when the upgrade phase ran, and is turned off with `MAGE_X_MIGRATE_SCHEMA_COMPARE=false`. It leaves out the tables in `MAGE_X_MIGRATE_SCHEMA_EXCLUDE`; see [Schema comparison exclusions](#schema-comparison-exclusions).

Each run of the command is limited by `MAGE_X_MIGRATE_TIMEOUT`, so the job's 45-minute limit leaves room for the three runs (fresh, release, and `HEAD`) at the default 10 minutes. Both scratch databases are dropped at the end, also after a failure. The job summary has one row per phase, and a failure names the phase, the step, and the reason, for example `migrations:apply: upgrade from v1.4.0 failed while applying HEAD's migrations on top of v1.4.0: exit status 1`.

Each scratch database is created empty and then gets the extensions in `MAGE_X_POSTGRES_EXTENSIONS`, like the test database. It does not get the `MAGE_X_POSTGRES_INIT_SQL` files, which may create tables and would hide a command that applies nothing; those files run only in `MAGE_X_POSTGRES_DB`, where `postgres:setup` applies them. The scratch databases are dropped with `DROP DATABASE ... WITH (FORCE)`, which needs PostgreSQL 13 or newer.

Locally:

```bash
magex postgres:up                         # apply connects with the MAGE_X_POSTGRES_* settings itself
magex migrations:apply
magex migrations:apply fresh-only=true    # skip the upgrade phase
magex migrations:apply base=v1.4.0        # upgrade from a specific branch, tag, or commit
magex postgres:down
```

The upgrade phase needs the release tags (`git fetch --tags`). Two `migrations:apply` runs against the same server at the same time interfere, because the scratch database names are fixed.

#### Schema comparison exclusions

`MAGE_X_MIGRATE_SCHEMA_EXCLUDE` lists the tables the comparison leaves out, comma-separated, as bare names (matched in every schema) or `schema.table`, with `*` and `?` wildcards. Unset, it is the bookkeeping tables of common migration tools, whose definition can change with the tool's version without any migration changing:

| Table                         | Tools                                  |
|-------------------------------|----------------------------------------|
| `schema_migrations`           | golang-migrate, dbmate, Rails          |
| `goose_db_version`            | goose                                  |
| `gorp_migrations`             | sql-migrate                            |
| `atlas_schema_revisions`      | Atlas                                  |
| `flyway_schema_history`       | Flyway                                 |
| `__diesel_schema_migrations`  | Diesel                                 |
| `knex_migrations`             | knex                                   |
| `knex_migrations_lock`        | knex                                   |
| `migrations`                  | Laravel, TypeORM, and others           |

A value replaces that list (`schema_migrations,audit.*_log`, say), and an empty value compares every table. `10-migrations.env` leaves the variable unset on purpose, because an empty value there would turn the default list off; set it in `90-project.env` only when you need to.

<br>

## Writing a migrate command

`MAGE_X_MIGRATE_COMMAND` can be any program that:

- **connects to the URL it is given**: the scratch database's URL is in `DATABASE_URL` (or the name in `MAGE_X_POSTGRES_URL_ENV`), for example `postgres://test:test@127.0.0.1:5432/magex_migrate_fresh?sslmode=disable`. Only the command sees it, and it is listed in `MAGE_X_ENV_PRESERVE` for the command, so a nested `magex` or another env-file loader keeps it. A command that connects elsewhere (from `DB_HOST` settings, say) leaves the scratch database empty, and the check fails because it finds no tables;
- **applies every pending migration** in order, exits 0 on success and non-zero on any failure;
- **records what it applied**, so a second run applies only what is new. The upgrade phase runs it at the release and then at `HEAD` against the same database;
- **works from the repository root, at the release too**: the upgrade phase runs the same command in the release's checkout.

The command runs without a shell. It is split into arguments like shell words; `$NAME` and `${NAME}` are replaced from the command's environment when it runs (`$$` then becomes a literal `$`, an unset variable is an error, and a value is never split into several arguments). In the env files, single-quote command values, which both loaders keep exactly as written. Pipes, redirection, and `&&` reach the program as plain arguments, so put such logic in a program or a script. The command cannot start with a `NAME=value` assignment; set such variables in the env files. When the program is an interpreter (`sh -c`, `psql -c`), let it read the variable itself rather than having `magex` expand it into the code it runs.

**A Go program in the repository** reads the URL itself:

```bash
MAGE_X_MIGRATE_COMMAND='go run ./cmd/migrate'
```

```go
// cmd/migrate/main.go applies the migrations in db/migrations to $DATABASE_URL.
package main

import (
	"errors"
	"log"
	"os"

	"github.com/golang-migrate/migrate/v4"
	_ "github.com/golang-migrate/migrate/v4/database/postgres"
	_ "github.com/golang-migrate/migrate/v4/source/file"
)

func main() {
	m, err := migrate.New("file://db/migrations", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	if err := m.Up(); err != nil && !errors.Is(err, migrate.ErrNoChange) {
		log.Fatal(err)
	}
}
```

**A migration CLI** takes the URL as an argument. Write the value in single quotes so the reference reaches the command unexpanded:

```bash
MAGE_X_MIGRATE_COMMAND='go run -tags postgres github.com/golang-migrate/migrate/v4/cmd/migrate@v4.20.1 -path db/migrations -database ${DATABASE_URL} up'
```

The contract-check jobs install only Go and MAGE-X, so a CLI must come from the command itself: `go run <module>@<version>` builds a pinned version, verified by the Go checksum database, without adding it to `go.mod`. A CLI that is already on `PATH` works the same way: `'migrate -path db/migrations -database ${DATABASE_URL} up'`.

**A tool that reads its own variable** can get the URL there directly: set `MAGE_X_POSTGRES_URL_ENV=GOOSE_DBSTRING` for goose (with `GOOSE_DRIVER=postgres` in `90-project.env`), for example. The name must not be one `magex` reserves (see the settings reference); `GOOSE_DBSTRING` is allowed. The tests then read the URL from that variable too, since `postgres:setup` exports it under the same name.

**Adopting the check.** The upgrade phase runs the command in the latest release's checkout. A release that has no migrations yet (no module directory, or no file matching `MAGE_X_MIGRATION_PATHS`) skips the phase with a notice naming the tag. A release that has migrations but no migrate command yet (for example, `cmd/migrate` is new in this pull request) fails the phase; set `MAGE_X_MIGRATE_BASE_REF` to a commit that has the command until the next release. Tags with a prefix, such as `api/v1.2.0`, are not searched; set `MAGE_X_MIGRATE_BASE_REF` for those too. When `MAGE_X_MIGRATE_TIMEOUT` expires, `magex` stops the process it started: with `go run` that is the `go` command, not the program it launched, so build the tool first if migrations can run long.

<br>

## OpenAPI checks

Specs are the files that `MAGE_X_OPENAPI_SPECS` matches (`api/**/*.yaml`, `api/**/*.yml`, and `api/**/*.json` by default) and that have a top-level `openapi` or `swagger` key; shared schema fragments are skipped. Globs that match no spec at all are a configuration error.

In CI the `openapi` job (`📜 OpenAPI Checks`) runs, in order:

1. `magex openapi:breaking`, when `ENABLE_OPENAPI_BREAKING_CHECK=true`;
2. `magex openapi:changelog`, whenever the breaking check ran, also after it failed, so the changelog is in the job summary next to the failure. It never fails on breaking changes;
3. `magex openapi:lint`, when `ENABLE_OPENAPI_LINT=true`, also after a failed breaking check, so one run reports every problem.

### Breaking-change check

- **Base.** With `MAGE_X_OPENAPI_BASE=pr-base` (the default), the pull request's base branch, or the commit before a push; `MAGE_X_BASE_REF` overrides both. A push that creates a ref, such as a release tag, has no such base, so the check is skipped there with a warning annotation and a job summary line, and the job passes; the pull request already compared the change. With `last-tag`, the base is the highest `vX.Y.Z` tag reachable from `HEAD` that does not point at `HEAD` itself, so a tag push compares the new release with the previous one.
- **When it runs.** Whenever the `HEAD` tree differs from the base tree (symlinks and submodules included), because a breaking change can sit in an external `$ref` outside the globs. When the trees are identical, it passes with a notice. In a shallow clone, a missing base is an error in GitHub Actions; the contract-check jobs fetch the full history.
- **Comparison.** The base commit is checked out into a temporary git worktree, so external `$ref`s resolve against the base tree, and every spec present at the base or `HEAD` is compared with oasdiff. A new spec passes with a notice. A removed spec is a breaking change (`api-spec-removed`). A spec moved with byte-identical content is a rename and is compared with its old path.
- **oasdiff configuration.** oasdiff runs in the base worktree and always gets an explicit `--config`: the base's `.oasdiff.*`, else the legacy `oasdiff.*`, else an empty configuration. A pull request cannot loosen its own check by editing that file; `magex` prints a notice when it changed. A base configuration that is a symlink or does not load is skipped with a warning, so it cannot block the change that fixes it.
- **Tool environment.** oasdiff and vacuum run without any `OASDIFF_*` or `VACUUM_*` variable, so an env file in the checkout cannot reconfigure them behind the reported settings.
- **Results.** oasdiff rates each change as breaking, a warning, or information. A breaking change that no allow rule covers is an error annotation on the spec (or on the external `$ref` file), a row in the job summary, and fails the check. An allowed one is a warning annotation that names every rule that matched, such as `[allowed by major version bump (1.4.0 -> 2.0.0)]`. oasdiff warnings are warning annotations and never fail.

### Allow rules

A breaking change passes when any enabled rule matches it:

| Rule               | Setting (default)                                     | Allows a breaking change when                                                       | Example                                                          |
|--------------------|-------------------------------------------------------|-------------------------------------------------------------------------------------|------------------------------------------------------------------|
| Pre-v1             | `MAGE_X_OPENAPI_ALLOW_BREAKING_PRE_V1` (`true`)       | The **base** spec's `info.version` has major version 0                              | `0.3.0` to `0.4.0`                                               |
| Major version bump | `MAGE_X_OPENAPI_ALLOW_BREAKING_ON_MAJOR` (`true`)     | `info.version` at `HEAD` has a higher major version than at the base                | `1.4.0` to `2.0.0` allows it; `1.4.0` to `1.5.0` does not        |
| Path version bump  | `MAGE_X_OPENAPI_ALLOW_BREAKING_ON_PATH_VERSION` (`true`) | The change is on a versioned path whose family has a higher version at `HEAD` than at the base | removing `/v1/users` once `/v2/users` exists       |
| Ignore file        | `MAGE_X_OPENAPI_IGNORE_FILE` (`.oasdiff-ignore` if present) | A line of the file lists the change                                           | see below                                                        |

Versions are read leniently: `0.3`, `v0.3.1`, and `0.3.1-beta` are pre-v1. A version that does not parse (`latest`, `1.x`, or none) turns the version rules off for that spec, with a notice. Dates and calendar versions with a four-digit year (`2024-11-15`, `20241115`, `2024.11.0`) are not semantic versions, so neither version rule applies to them. Calendar versions with a two-digit year (`24.11.0`) cannot be told apart from semantic versions: `24.11.0` to `25.1.0` counts as a major version bump, so turn `MAGE_X_OPENAPI_ALLOW_BREAKING_ON_MAJOR` off if your API uses them.

A path's **family** is everything before its first segment that is `v` followed by digits:

| Path                | Family    | Version     |
|---------------------|-----------|-------------|
| `/v1/users`         | `/`       | 1           |
| `/admin/v1/users`   | `/admin/` | 1           |
| `/api/v2beta/users` | none      | unversioned |
| `/users`            | none      | unversioned |

When the base has `/v1/users` and `/admin/v1/stats` and `HEAD` replaces `/v1/users` with `/v2/users`, removing `/v1/users` is allowed (family `/` went from v1 to v2), but a breaking change to `/admin/v1/stats` is not (family `/admin/` is still at v1).

The **ignore file** lists accepted changes, one per line. oasdiff matches a line, case-insensitively, when it contains the change's method, path, and description; a removed spec is listed as `api-spec-removed <spec path>`:

```text
# .oasdiff-ignore
GET /admin/v1/stats api path removed without deprecation
GET /v1/users removed the required property `email` from the response with the `200` status
api-spec-removed api/legacy/openapi.yaml retired in favour of api/v2/openapi.yaml
```

`magex` runs oasdiff with and without the file, so ignored changes are still reported, as warnings. A removed spec can only be allowed by the pre-v1 rule or an `api-spec-removed` line.

**Policy consequences.** The defaults favour intentional, versioned breaks. Know what they allow:

- Adding any `/vN+1/...` path to a family allows **every** breaking change on that family's `/vN/...` paths in the same change, not only on the paths that gained a version.
- A base spec still at a framework's default `0.x` version (`0.0.1`, `0.1.0`) allows every breaking change. If clients already rely on the API, set a real `info.version` or turn the pre-v1 rule off.
- A major version bump allows every breaking change in that spec, so review a major release's whole diff.
- For a strict policy, set all three `MAGE_X_OPENAPI_ALLOW_BREAKING_*` settings to `false`: only the ignore file can then allow a breaking change, one reviewed line at a time.
- Apart from oasdiff's own configuration, everything that steers the check comes from the pull request itself: the `MAGE_X_*` settings in `.github/env/` (the allow rules included), `.oasdiff-ignore`, and the lint ruleset. A pull request that edits them changes its own check, visibly in its diff. To require review by the API's owners, list them in `CODEOWNERS`:

  ```text
  /.github/env/   @your-org/api-owners
  /.oasdiff*      @your-org/api-owners
  /oasdiff.*      @your-org/api-owners
  /.vacuum*       @your-org/api-owners
  /.spectral*     @your-org/api-owners
  ```

### Lint

`magex openapi:lint` runs vacuum on every spec with the ruleset from `MAGE_X_OPENAPI_LINT_RULESET`, else `.vacuum.yaml`, `.vacuum.yml`, `.spectral.yaml`, `.spectral.yml`, or `.spectral.json` when one exists, else vacuum's recommended rules. The ruleset is read at `HEAD` and must enable something: an `extends` that is not empty or entirely `off`, or a `rules` mapping with a rule that is not `off`. Anything else, such as `{}`, `rules: {}`, or `extends: [[vacuum:oas, off]]`, is a configuration error:

```yaml
# .vacuum.yaml
extends: [[spectral:oas, recommended]]
rules:
  info-contact: off
```

Findings at or above `MAGE_X_OPENAPI_LINT_FAIL_SEVERITY` (`error` by default) are error annotations and fail the lint; other `error` and `warn` findings are warnings, and `info` and `hint` findings are notices. `none` reports without failing. vacuum runs with an empty configuration file, so a `vacuum.conf.yaml` in the repository cannot change the ruleset behind the reported one.

### Locally

```bash
magex openapi:breaking                          # against the default branch (origin/HEAD)
magex openapi:breaking base=v1.4.0              # against a branch, tag, or commit
magex openapi:breaking spec=api/openapi.yaml    # only this spec, including uncommitted edits
magex openapi:changelog                         # the changelog, on stdout
magex openapi:lint
```

<br>

## Generated code check

Turn it on with `ENABLE_GENERATED_CODE_CHECK=true`. In CI the `generated-code` job (`🧬 Generated Code Check`) runs `magex generate:check` on the fresh checkout, which:

1. Refuses to start unless the working tree is clean (`git status --porcelain --untracked-files=all` prints nothing). No step before it writes into the workspace.
2. Runs `MAGE_X_GENERATE_COMMAND` at the repository root, without a shell. `MAGE_X_GENERATE_TIMEOUT` limits the whole command, and each module's `go generate` run inside `magex generate`. The default, `magex generate`, runs `go generate ./...` in every Go module of the repository, skipping `vendor`, `testdata`, directories whose names start with `_` or `.`, and the modules in `MAGE_X_TEST_EXCLUDE_MODULES`. It runs only in modules that contain a `//go:generate` directive; when it finds no Go module at all (none, or every one excluded), the check fails rather than pass without generating anything.
3. Fails when the command modified, added, or deleted any file that git does not ignore, with an error annotation titled `generated code drift` on each file, `git diff --stat`, and the diff (capped at `MAGE_X_GENERATE_DIFF_LINES` lines and 256 KiB) in the log and the step summary. The message ends with ``run `magex generate` and commit the result``.

Locally:

```bash
magex generate          # regenerate
magex generate:check    # needs a clean tree; on drift it leaves the regenerated files in place
git diff                # review the regenerated files, then commit them
```

When the generation command itself fails or times out, its partial output is not something to commit: the check lists the files it left changed and prints the `git restore` and `git clean` commands that discard them. Point `MAGE_X_GENERATE_COMMAND` at a script (`'bash scripts/generate.sh'`) to run several steps.

### Generator tools

**Prefer go.mod `tool` directives** (Go 1.24 and later). The version is pinned in `go.mod`, verified by `go.sum`, identical for every developer and CI run, and needs no install step:

```bash
go get -tool golang.org/x/tools/cmd/stringer@v0.30.0
```

```go
//go:generate go tool stringer -type=Color
```

**`MAGE_X_GENERATE_TOOLS`** is the alternative for generators that cannot be tool dependencies of the module. It lists `package@version` entries, separated by commas or spaces, with exact versions only: `vX.Y.Z`, a prerelease, or a pseudo-version. `latest`, branches, ranges, one package at two versions, and two packages with the same binary name are rejected. `magex` installs each with `go install` into its own versioned directory in its tool cache, verified by the Go checksum database (it warns when `GOSUMDB=off`, or a `GONOSUMDB` or `GOPRIVATE` pattern, skips that check), and puts those directories first on `PATH` for the generation command only:

```bash
MAGE_X_GENERATE_TOOLS="golang.org/x/tools/cmd/stringer@v0.30.0"
```

```go
//go:generate stringer -type=Color
```

Generators that are not Go programs are not installed by either mechanism; the job has only Go, MAGE-X, and the runner image's tools.

<br>

## Pass, fail, and skip semantics

| Check              | Passes                                                        | Fails                                                                                                                                     | Passes with a notice or warning                                                                                     |
|--------------------|---------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| PostgreSQL setup   | Server ready, extensions and init SQL applied, URL exported   | Server not ready within the retries; an extension or init SQL statement fails; an init SQL file is missing or a symlink                  | (none)                                                                                                              |
| Migration lint     | No violation in the selected files                            | Any squawk violation; globs match no file; an invalid squawk config                                                                       | No migration changed since the base; every selected file excluded by `excluded_paths`; a tag push (lint skipped)   |
| Migration apply    | Every phase that ran passed                                   | The command exits non-zero or times out; a run added no tables to its scratch database; the schemas differ; PostgreSQL is unreachable    | No release tag, or a release with no migrations yet (the upgrade and the schema comparison are skipped); `pg_dump` unavailable (comparison skipped) |
| OpenAPI breaking   | No breaking change, or every one allowed                      | A breaking change no rule allows; no base in a `pull_request` or `merge_group` run, or in a shallow clone; globs match no spec          | Identical trees since the base; no base on a push, such as a tag push (a warning annotation); `last-tag` before the first release |
| OpenAPI changelog  | Always, unless it errors                                      | Only configuration or tool errors                                                                                                         | (none)                                                                                                              |
| OpenAPI lint       | No finding at or above the fail severity                      | A finding at or above it; globs match no spec; a ruleset that enables nothing or does not load                                           | (none)                                                                                                              |
| Generated code     | The command changed no file                                   | A file changed, was added, or was deleted; the tree was dirty before the command; the command failed or timed out; `magex generate` found no Go module | No `//go:generate` directive found (nothing to generate)                                                            |

Two rules hold for every check:

- **A switch that is on but finds nothing to check is a configuration error.** Globs that match no migration or no spec fail the job, because an enabled check that checks nothing is almost always a wrong path.
- **Nothing relevant changed means a pass with a notice.** The migration lint passes when no migration changed since the base, and the breaking-change check when no file changed at all. The apply check, the OpenAPI lint, and the generated code check do not depend on the base and always run.

Invalid setting values fail before anything runs, with an error that names the variable.

<br>

## Security model

- **Least privilege.** `fortress-contract-checks.yml` starts from `permissions: {}`, and each job gets only `contents: read`. The checkout does not persist credentials, and the jobs take no secrets, so they run on fork pull requests too. They run the pull request's own migrate command and generators with nothing to steal, just as the test jobs run its tests.
- **Pinned and verified tools.** squawk is a prebuilt binary: `magex` downloads it over HTTPS only (redirects included), accepts it only when its SHA-256 matches the committed pin for the platform, verifies it again before every run (a restored cache is never trusted), and runs it by absolute path. The constitution allows prebuilt binaries only under these conditions (Principle I, v1.1.0). oasdiff, vacuum, and `MAGE_X_GENERATE_TOOLS` are installed with `go install` at exact versions, verified by the Go checksum database, which `magex` never disables, and checked with `go version -m` before each run.
- **Digest-pinned images.** The PostgreSQL image is pinned by `@sha256:` digest (setup warns when it is not). The busybox placeholder used when the service is off is pinned by tag and digest, and every workflow and fixture repeats the same reference, which Guardian's `TestServiceImagePinsMatch` checks.
- **No shell.** Configured commands are split into arguments and run directly. Expanded values never become extra arguments, and error messages name the command without repeating its arguments, which may hold expanded values.
- **Escaped output.** Annotation messages and properties are escaped, and output that contains file names or tool messages is wrapped in `::stop-commands::`, so a crafted file name cannot inject a workflow command. Repository files (specs, the ignore file, the ruleset, init SQL, changed files) are never read through a symlink or from inside `.git`, and globs never reach into `.git`, so a pull request cannot make a check print another file, such as `.git/config`.
- **Safe `GITHUB_ENV` writes.** `magex` exports variables with the heredoc form and a random delimiter (`NAME<<MAGEX_EOF_<random>`), so a value cannot add another variable, and it refuses reserved names such as `PATH` and `GITHUB_*`.
- **The base's oasdiff configuration.** Only the base commit's `.oasdiff.*` (or legacy `oasdiff.*`) file applies, so a pull request cannot relax its own breaking-change check through it, and oasdiff and vacuum ignore `OASDIFF_*` and `VACUUM_*` variables. The `MAGE_X_*` settings, the ignore file, and the ruleset do come from the pull request; protect them with `CODEOWNERS` (see the policy consequences above).
- **External `$ref`s.** `magex` never reads a repository file through a symlink, but oasdiff and vacuum follow a spec's external `$ref`s on their own, including symlinks, absolute paths, and URLs. The jobs hold no secrets, so a crafted reference has nothing to read beyond the runner.
- **`pull_request`, not `pull_request_target`.** The contract checks run on `pull_request` events, where the job has no secrets. Running them in a `pull_request_target` job, which has secrets, would execute the pull request's code there; `magex` takes no comparison base from such events, and the breaking-change check then fails with that advice.
- **Local PostgreSQL.** `postgres:up` publishes the server on `127.0.0.1` only, keeps its data on tmpfs, and removes only containers `magex` created. In CI the service lives for one job on an ephemeral runner.
- **The fixed test password is not a secret.** `MAGE_X_POSTGRES_PASSWORD=test` protects a throwaway database that holds only test data. It lives in a committed file so it reaches the container, `magex`, and the URL without secrets plumbing, and it is not masked, which would garble every "test" in the logs. Never point these settings at a database that holds real data.
- **Init SQL is code.** Files in `MAGE_X_POSTGRES_INIT_SQL` are psql scripts: meta-commands such as `\!` run programs wherever psql runs. Review them like the rest of the repository.

<br>

## Troubleshooting

### A setting from the shell is ignored

`magex` loads `.github/env/*.env` at startup, and their values replace the process environment. `MAGE_X_POSTGRES_PORT=55432 magex postgres:up` therefore has no effect, because `20-postgres.env` sets `MAGE_X_POSTGRES_PORT`. Instead:

- put the override in `.github/env/99-local.env`, which git ignores, loads last, and skips when `CI=true`; or
- list the variable in `MAGE_X_ENV_PRESERVE` for a one-off run (the list itself is read only from the environment):

  ```bash
  MAGE_X_ENV_PRESERVE=MAGE_X_POSTGRES_PORT MAGE_X_POSTGRES_PORT=55432 magex postgres:up
  ```

A variable that no env file sets, such as `MAGE_X_BASE_REF`, works as a plain prefix. The same precedence applies in CI: a step's `env:` cannot override a value the env files set for `magex`.

### DATABASE_URL points at the wrong database

When an env file defines the URL variable (a `DATABASE_URL` for local development, say), `magex` loads that value in every later step and it replaces the URL that `postgres:setup` exported. Setup and `postgres:setup` warn about it. Remove it from the committed env files (a local value in `99-local.env` is skipped in CI), or run the tests with `magex postgres:test`, which preserves its URL.

### Tests pass without touching the database

Go caches passing test results and replays them while the test binary, the files the test opened, and the environment variables it read are unchanged. The database is not an input Go can see: a new server image, a changed init SQL file, or a different schema leaves the cache key unchanged, and in CI `setup-go-with-cache` restores the build cache that holds those results. Run database tests with `-count=1`. To apply it to every `go test` run in CI and locally, set it in `90-project.env` (other `go` commands ignore it):

```bash
GOFLAGS=-count=1
```

### No comparison base, or no release tag

`magex` never fetches. The contract-check jobs check out the full history and tags (`fetch-depth: 0`); a custom workflow that runs these commands needs the same, or `MAGE_X_BASE_REF`. Without the history, `openapi:breaking` fails in a pull request with a `no comparison base` error, the migration lint checks every file, and the apply check skips the upgrade. Locally, run `git fetch --tags`, and `git remote set-head origin --auto` when `origin/HEAD` is missing.

### Release tag runs

A push that creates a ref, such as a release tag, has no comparison base. On a tag push:

- the migration lint is skipped, with a notice in the job summary, because it would otherwise check every migration (the pull request and the default-branch push already linted them);
- `openapi:breaking` with `pr-base` is skipped with a warning annotation and passes; with `last-tag` it compares the release with the previous one;
- the migration apply check and the generated code check run as usual; the upgrade starts from the previous release, since a tag on `HEAD` is ignored.

Elsewhere without a base (a local clone with no `origin/HEAD`, or `all=true`), the lint checks every file. If migrations that shipped before you enabled the lint have violations, list them in `excluded_paths` in `.squawk.toml`.

### Private modules

The contract-check jobs take no secrets, so they cannot authenticate to private module hosts: a migrate command, generator, or `go run` that needs a `GOPRIVATE` module fails to download it. Private modules are not supported in these jobs. Vendor them (`go mod vendor`) or keep the commands buildable from public modules.

### Specs under docs/ are not checked

A pull request that changes only Markdown files or files under `docs/` is treated as docs-only and skips the pipeline, the OpenAPI checks included. Keep specs outside `docs/` (the default globs read `api/`).

### Bumping pinned versions

go-broadcast's version updater keeps the default pins current: the squawk version with its five digests, oasdiff, vacuum, and the PostgreSQL image (moved to the newest tag on its track, with that tag's digest). It rewrites every copy of a pinned digest or image reference under `.github/`, this guide included. To run other versions in one repository, override the pins in `90-project.env`. The tool cache keys include the pins, so CI installs the new version once and caches it again.

- **squawk**: change `MAGE_X_SQUAWK_VERSION` and all five `MAGE_X_SQUAWK_SHA256_*` digests together; a version without its digest fails with the name of the missing variable. GitHub publishes each release asset's digest:

  ```bash
  gh api repos/sbdchd/squawk/releases/tags/vX.Y.Z --jq '.assets[] | "\(.name) \(.digest)"'
  ```

  | Release asset            | Setting                              |
  |--------------------------|--------------------------------------|
  | `squawk-linux-x64`       | `MAGE_X_SQUAWK_SHA256_LINUX_AMD64`   |
  | `squawk-linux-arm64`     | `MAGE_X_SQUAWK_SHA256_LINUX_ARM64`   |
  | `squawk-darwin-x64`      | `MAGE_X_SQUAWK_SHA256_DARWIN_AMD64`  |
  | `squawk-darwin-arm64`    | `MAGE_X_SQUAWK_SHA256_DARWIN_ARM64`  |
  | `squawk-windows-x64.exe` | `MAGE_X_SQUAWK_SHA256_WINDOWS_AMD64` |

- **oasdiff and vacuum**: change `MAGE_X_OASDIFF_VERSION` or `MAGE_X_VACUUM_VERSION` (exact `vX.Y.Z`). The Go checksum database verifies the new version; the first run builds it (vacuum takes a few minutes).
- **Generators**: `go get -tool <package>@<version>`, or edit `MAGE_X_GENERATE_TOOLS`.
- **PostgreSQL image**: change the tag and the digest of `MAGE_X_POSTGRES_IMAGE` together, using the multi-platform index digest so it works on amd64 and arm64 runners:

  ```bash
  docker buildx imagetools inspect postgres:<tag>    # the Digest: line
  ```

  `MAGE_X_SQUAWK_PG_VERSION` follows the image tag unless you set it. The CI service puts tmpfs on `/var/lib/postgresql`, where PostgreSQL 18 and newer images keep their data; older images keep it in the `/var/lib/postgresql/data` volume instead.

### The tool cache

The contract-check jobs restore the MAGE-X tool cache before the checks and save it at the end, also after a failed check, keyed on the runner OS and architecture, the job's pins, `MAGE_X_VERSION`, and (for go-installed tools) `GO_PRIMARY_VERSION`. A cancelled run saves nothing, and an exact cache hit is not saved again. `magex` checks every cached tool before it runs it and reinstalls one that does not match: a prebuilt binary must match its pinned SHA-256, and a go-installed tool must report the pinned package and version in its build info (`go version -m`). To force a fresh install, change a pin or delete the `magex-tools-*` entry under the repository's Actions caches.

### Windows and macOS

- **CI**: the PostgreSQL service and the apply check need Linux runners. The test matrix accepts only Linux runners, and setup rejects the apply check on a macOS or Windows `PRIMARY_RUNNER`. The migration lint, the OpenAPI checks, and the generated code check also run on macOS (squawk has macOS pins; the tool cache is `~/Library/Caches/magex`).
- **macOS, locally**: `postgres:up` and `postgres:test` need a Docker engine (Docker Desktop or another). The tool cache is `~/Library/Caches/magex`.
- **Windows, locally**: use `magex postgres:test`, since the `eval "$(magex postgres:up)"` form needs a POSIX shell. squawk is pinned for `windows/amd64` only; on other platforms `migrations:lint` fails and says so. The tool cache is `%LocalAppData%\magex`. Command settings keep backslashes in paths such as `C:\tools\migrate.exe`.

<br>

## Settings reference

Every setting the four env files define, with its default, plus `MAGE_X_MIGRATE_SCHEMA_EXCLUDE`, which `10-migrations.env` documents but leaves unset. Booleans are `true` or `false`; durations are Go durations such as `10m` or `90s`.

### 20-postgres.env

| Setting                           | Default                                                                                 | Meaning                                                                                                                                   |
|-----------------------------------|-----------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| `ENABLE_POSTGRES_SERVICE`         | `false`                                                                                 | Start a PostgreSQL service container in the test-matrix and benchmark jobs and run `magex postgres:setup` before the tests.               |
| `MAGE_X_POSTGRES_IMAGE`           | `postgres:18.7@sha256:64c8b0d31e4ab6ea665e8426ea406a94bf52de3c05b3a4a8bf713704eefa9328` | Image for the CI services and `postgres:up`. Keep the `@sha256:` digest; an undigested image logs a warning. The apply check needs PostgreSQL 13+. |
| `MAGE_X_POSTGRES_DB`              | `test`                                                                                  | Database created at container startup: letters, digits, `_`, and `-`, starting with a letter or `_`, at most 63 characters.             |
| `MAGE_X_POSTGRES_USER`            | `test`                                                                                  | Superuser created at container startup, same rules as the database name.                                                                  |
| `MAGE_X_POSTGRES_PASSWORD`        | `test`                                                                                  | Its password: a fixed credential for a throwaway database, not a secret.                                                                  |
| `MAGE_X_POSTGRES_PORT`            | `5432`                                                                                  | Host port mapped to the container's 5432 (1-65535); the URL uses it. With the service on, not `REDIS_PORT` or 9999.                       |
| `MAGE_X_POSTGRES_EXTENSIONS`      | (none)                                                                                  | Comma-separated extensions created before the tests and in the apply check's scratch databases; names match `^[a-z_][a-z0-9_-]*$`, at most 63 characters. |
| `MAGE_X_POSTGRES_INIT_SQL`        | (none)                                                                                  | Comma-separated SQL files, relative to the repository root, run in order after the extensions, in `MAGE_X_POSTGRES_DB` only.             |
| `MAGE_X_POSTGRES_INITDB_ARGS`     | (none)                                                                                  | Passed to the image as `POSTGRES_INITDB_ARGS`, e.g. `--locale=C --encoding=UTF8`.                                                         |
| `MAGE_X_POSTGRES_URL_ENV`         | `DATABASE_URL`                                                                          | Variable that receives the connection URL; not a name `magex` reserves (`GITHUB_*`, `GIT_*`, `MAGE_X_*`, `XDG_*`, go settings such as `GOFLAGS`, `CC`, `PATH`, proxy variables, and the like). `GOOSE_DBSTRING` is allowed. |
| `MAGE_X_POSTGRES_HEALTH_RETRIES`  | `10`                                                                                    | Readiness checks before giving up (1-1000).                                                                                               |
| `MAGE_X_POSTGRES_HEALTH_INTERVAL` | `2`                                                                                     | Pause between readiness checks: whole seconds (`2`) or a Go duration (`500ms`), from 1ms to 86400s.                                       |
| `MAGE_X_POSTGRES_HEALTH_TIMEOUT`  | `5`                                                                                     | Time limit of one readiness check: whole seconds (`5`) or a Go duration (`5s`), from 1ms to 86400s.                                       |

### 10-migrations.env

| Setting                              | Default                                                            | Meaning                                                                                                                                                                       |
|--------------------------------------|--------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ENABLE_MIGRATION_LINT`              | `false`                                                            | Run `magex migrations:lint` in the contract checks.                                                                                                                           |
| `ENABLE_MIGRATION_APPLY_CHECK`       | `false`                                                            | Run `magex migrations:apply` in the contract checks. Needs `MAGE_X_MIGRATE_COMMAND` and a Linux `PRIMARY_RUNNER`.                                                             |
| `MAGE_X_MIGRATION_PATHS`             | `db/migrations/**/*.sql`                                           | Comma-separated globs of the migration files, relative to the repository root; `**` spans directories. Globs that match no file fail the lint.                               |
| `MAGE_X_MIGRATION_LINT_CHANGED_ONLY` | `true`                                                             | Lint only the migrations added or modified since the base; `false` lints every file.                                                                                          |
| `MAGE_X_SQUAWK_VERSION`              | Pinned in `10-migrations.env`                                      | squawk release, exact `vX.Y.Z`. Kept current by go-broadcast together with the five digests; an override changes all six.                                                    |
| `MAGE_X_SQUAWK_SHA256_LINUX_AMD64`   | `def514307e277cb4cd3a9de2c5c7b8eb1b600d02466afe45266b55737a2d6cc0` | SHA-256 of `squawk-linux-x64`.                                                                                                                                                |
| `MAGE_X_SQUAWK_SHA256_LINUX_ARM64`   | `75deab7c0b2982f6806fdde1ba03d7505d06d5c906e34793d985177351d48b77` | SHA-256 of `squawk-linux-arm64`.                                                                                                                                              |
| `MAGE_X_SQUAWK_SHA256_DARWIN_AMD64`  | `d688d4940b29f08a138ffe5a133e781593d790c2b5f8f301865ddbcc4c90fc2f` | SHA-256 of `squawk-darwin-x64`.                                                                                                                                               |
| `MAGE_X_SQUAWK_SHA256_DARWIN_ARM64`  | `7bf59e81ba20e523cf31bfad4cb2664fec300456bf9014b35cba6d49e5d5c5aa` | SHA-256 of `squawk-darwin-arm64`.                                                                                                                                             |
| `MAGE_X_SQUAWK_SHA256_WINDOWS_AMD64` | `5fcc08221ea16a1cca8747c7b2f806898150f07588e680682f829711d85ea249` | SHA-256 of `squawk-windows-x64.exe`.                                                                                                                                          |
| `MAGE_X_SQUAWK_CONFIG`               | (none: squawk finds `.squawk.toml`)                                | squawk config file, relative to the repository root or absolute. A missing file is an error.                                                                                 |
| `MAGE_X_SQUAWK_PG_VERSION`           | (none: see meaning)                                                | PostgreSQL version squawk lints for, e.g. `17`. Empty: `pg_version` from the squawk config, else the version in the `MAGE_X_POSTGRES_IMAGE` tag, else none, with a warning.  |
| `MAGE_X_MIGRATE_COMMAND`             | (none; required by the apply check)                                | Command that applies every pending migration to the URL in `MAGE_X_POSTGRES_URL_ENV`. Runs without a shell; `$NAME` and `${NAME}` expand when it runs.                      |
| `MAGE_X_MIGRATE_BASE_REF`            | (none: the latest release tag)                                     | Branch, tag, or commit the upgrade phase starts from. Empty: the highest `vX.Y.Z` tag reachable from the base, ignoring a tag on `HEAD`.                                     |
| `MAGE_X_MIGRATE_TIMEOUT`             | `10m`                                                              | Time limit of each run of the command: a Go duration or whole seconds.                                                                                                        |
| `MAGE_X_MIGRATE_SCHEMA_COMPARE`      | `true`                                                             | Compare the fresh and upgraded schemas with `pg_dump` after both phases pass.                                                                                                 |
| `MAGE_X_MIGRATE_SCHEMA_EXCLUDE`      | (unset: nine migration-tool bookkeeping tables)                    | Tables the schema comparison leaves out: bare names (any schema) or `schema.table`, with `*` and `?`. Unset: `schema_migrations`, `goose_db_version`, `gorp_migrations`, `atlas_schema_revisions`, `flyway_schema_history`, `__diesel_schema_migrations`, `knex_migrations`, `knex_migrations_lock`, `migrations`. Empty: compare every table. Only a comment in the file, since an empty value would turn the default off. |

### 10-openapi.env

| Setting                                         | Default                                     | Meaning                                                                                                                                               |
|-------------------------------------------------|---------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ENABLE_OPENAPI_BREAKING_CHECK`                 | `false`                                     | Run `magex openapi:breaking` and then `magex openapi:changelog` in the contract checks.                                                               |
| `ENABLE_OPENAPI_LINT`                           | `false`                                     | Run `magex openapi:lint` in the contract checks.                                                                                                      |
| `MAGE_X_OPENAPI_SPECS`                          | `api/**/*.yaml,api/**/*.yml,api/**/*.json`  | Comma-separated globs of the specs; files without a top-level `openapi` or `swagger` key are skipped. Globs that match no spec fail the check.       |
| `MAGE_X_OPENAPI_BASE`                           | `pr-base`                                   | `pr-base`: the pull request base or the commit before a push (`MAGE_X_BASE_REF` overrides). `last-tag`: the latest release tag below `HEAD`.          |
| `MAGE_X_OPENAPI_ALLOW_BREAKING_PRE_V1`          | `true`                                      | Allow breaking changes while the base spec's `info.version` is below 1.0.0.                                                                           |
| `MAGE_X_OPENAPI_ALLOW_BREAKING_ON_MAJOR`        | `true`                                      | Allow breaking changes when `info.version` gains a major version. Two-digit-year calendar versions (`24.11.0`) count as semantic versions.           |
| `MAGE_X_OPENAPI_ALLOW_BREAKING_ON_PATH_VERSION` | `true`                                      | Allow breaking changes on a versioned path when its family gains a higher `/vN` version.                                                              |
| `MAGE_X_OPENAPI_IGNORE_FILE`                    | (none: `.oasdiff-ignore` when it exists)    | oasdiff ignore file of accepted breaking changes, inside the repository. A missing file, a symlink, or a path outside the repository is an error.    |
| `MAGE_X_OASDIFF_VERSION`                        | Pinned in `10-openapi.env`                  | oasdiff module version, exact `vX.Y.Z`, installed with `go install`. Kept current by go-broadcast.                                                    |
| `MAGE_X_VACUUM_VERSION`                         | Pinned in `10-openapi.env`                  | vacuum module version, exact `vX.Y.Z`, installed with `go install`. Kept current by go-broadcast.                                                     |
| `MAGE_X_OPENAPI_LINT_RULESET`                   | (none: `.vacuum.yaml` or `.spectral.yaml`)  | vacuum or Spectral ruleset inside the repository, read at `HEAD`; it must enable at least one rule. Empty: a default ruleset file when one exists, else vacuum's recommended rules. |
| `MAGE_X_OPENAPI_LINT_FAIL_SEVERITY`             | `error`                                     | Lowest vacuum severity that fails the lint: `error`, `warn`, `info`, `hint`, or `none` (report only).                                                 |

### 10-generate.env

| Setting                       | Default          | Meaning                                                                                                                                                  |
|-------------------------------|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ENABLE_GENERATED_CODE_CHECK` | `false`          | Run `magex generate:check` in the contract checks.                                                                                                       |
| `MAGE_X_GENERATE_COMMAND`     | `magex generate` | Command that regenerates the code, run from the repository root without a shell; `$NAME` and `${NAME}` expand when it runs.                             |
| `MAGE_X_GENERATE_TOOLS`       | (none)           | Generators to `go install` first, as `package@version` entries with exact versions, for generators that cannot be go.mod `tool` directives.             |
| `MAGE_X_GENERATE_DIFF_LINES`  | `200`            | Maximum diff lines printed on drift (the diff is also cut at 256 KiB); `0` lists the files without the diff.                                            |
| `MAGE_X_GENERATE_TIMEOUT`     | `10m`            | Time limit of the whole command, and of each module's `go generate` run inside `magex generate`; `0` means no limit.                                     |

### Related variables

These are not in the env files but change how the checks run:

| Variable                     | Set by                                    | Meaning                                                                                                                                       |
|------------------------------|-------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| `MAGE_X_BASE_REF`            | You (usually a shell prefix, locally)      | Comparison base for the migration lint, the breaking-change check, and the upgrade's tag search; any branch, tag, or commit (its merge-base with `HEAD` is used). |
| `MAGE_X_ENV_PRESERVE`        | You (the shell only)                       | Comma-separated variables that the env files must not replace when already set. `postgres:test` and `migrations:apply` add their URL variable for the commands they run. |
| `MAGE_X_POSTGRES_CONTAINER`  | The workflows (`job.services.postgres.id`) | Container that `magex` runs `pg_isready`, `psql`, and `pg_dump` in with `docker exec`.                                                        |
| `GOFLAGS`                    | You (`90-project.env`)                     | `-count=1` turns off Go's test cache for every `go test` run (see [Troubleshooting](#tests-pass-without-touching-the-database)).               |

<br>

---

[← Back to README](../../README.md)
