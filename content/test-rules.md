# Test Rules

The portable test-management spine that `rasa.module.tests` installs at
`.claude/test-rules.md`. It covers the test **registry**, the **stamp**
discipline, the named-**suite** model, the container green-light pattern,
and the "tasks need tests" rule. **Read this file when adding a test,
running a suite, or wiring tests into a deploy gate.**

This file is **Element-owned** — it refreshes on upgrade. The module
provides **structure** and **stamps**; it deliberately does **not** decide
the one thing that varies per project:

1. **The actual test command(s)** — `xcodebuild test` / `jest` / `pytest`
   / `go test` / a bash script — and
2. **The framework + where tests physically live** — XCTest in Xcode,
   jest alongside source, pytest in `tests/`, etc.

Both live in the project-owned **`.claude/test-runner.md`** (the test
analogue of the task module's done-gate and the release module's
release-gate). The skills read the runner to learn how to *run* tests;
this file defines how tests are *tracked*. **The module never moves your
tests — it references them via stamps. Tests live where their native
framework wants them.**

## Soft cross-references (degrade gracefully)

This module stands alone, but plays well with its siblings when they are
mounted. Every cross-reference below is **soft** — a convention, not a
hard dependency:

- **`rasa.module.tasks`** — a test stamp's `task:` field references the
  `TASK-NNN` id the test was born from ("tasks need tests"). If the tasks
  module isn't mounted, leave `task:` blank or use a freeform note;
  nothing breaks.
- **`rasa.module.pipelines`** — a suite is the gate a pipeline stage
  (`build/stages/30-test.sh`) invokes: the stage selects a suite, resolves
  its member stamps, and runs each `run_command`. Without the pipelines
  module, a suite is still a runnable grouping — `/suite show <name>`
  prints the commands; run them directly.
- **`rasa.module.releases`** — the release module's "tests green"
  readiness check can run a named suite (e.g. `tests/suites/prod-gate.md`)
  instead of a raw command. Without the releases module, suites still gate
  whatever invokes them.

## The registry — `tests/TESTS.md`

`tests/TESTS.md` is the **live test registry** (project-owned, seeded
once): a dated, append-only log of when test stamps were created, what
status changes happened (active → quarantined → retired), and
surface-level audit info. Same shape as a `MIGRATIONS.md` — newest entries
appended, never rewritten in place.

The module ships an empty template; the project (or `/test`, or `/suite`)
appends rows. The user does not maintain this file by hand — the skills
keep it current.

## Stamps

A **test stamp** is YAML frontmatter at the top of a markdown file under
`tests/stamps/` — the machine-readable identity that skills parse, with a
human-readable body below. Stamps follow the universal stamp conventions
(snake_case fields, lowercase, ISO dates, cross-references by `name`).
There are two stamp models: `test` (one test) and `test-suite` (a
grouping).

### Stamp: `test`

**Where it lives:** `tests/stamps/<YYYYMMDD>_<NNN>_<slug>.md`
**Purpose:** Identify a single test — what it proves, where it lives, how
to run it.

```yaml
---
name: user-auth-flow
kind: test
test_kind: unit                       # unit / integration / smoke / regression / e2e / container
language: swift                       # swift / typescript / python / bash / go / ...
location: ios/MyAppTests/UserAuthFlowTests.swift
run_command: xcodebuild test -scheme MyApp -only-testing:MyAppTests/UserAuthFlowTests
task: TASK-042                        # soft ref to the tasks module; blank if none
created: 2026-06-24
status: active                        # active / quarantined / retired
tags: [auth, critical]
---

# Test: user-auth-flow

What this test covers, why it matters, what failure mode it catches.

**Covers:**
- Successful sign-in with valid credentials
- Rejected sign-in with invalid credentials
- Token refresh after expiry

**Why it matters:**
Auth failures are user-facing and prod-impacting. Member of the
`pre-deploy` suite.
```

**Fields:**

| Field | Required | Type | Description |
|---|---|---|---|
| `name` | yes | string (kebab-case) | Stable identity. Matches filename slug. |
| `kind` | yes | const `test` | Stamp discriminator. |
| `test_kind` | yes | enum | unit / integration / smoke / regression / e2e / container |
| `language` | yes | string | Test language (swift, typescript, python, bash, go, …) |
| `location` | yes | string | Path to test source (native location — NOT moved by this module) |
| `run_command` | yes | string | Shell command that runs this specific test |
| `task` | no | string | Originating task id (e.g. `TASK-042`) — soft ref to the tasks module |
| `created` | yes | date (YYYY-MM-DD) | When the stamp was created |
| `status` | yes | enum | active / quarantined / retired |
| `tags` | no | array | Free-form classification |

The `run_command` is the per-test escape hatch. The project-wide *how to
run the whole layer* (unit / integration / e2e / container) is declared
once in `.claude/test-runner.md` — a stamp's `run_command` is a specific
invocation within that framework, not a redefinition of it.

### Stamp: `test-suite`

**Where it lives:** `tests/suites/<name>.md`
**Purpose:** Group related tests for use as a gate.

```yaml
---
name: pre-deploy
kind: test-suite
suite_kind: gate                       # gate / regression / smoke / nightly
runs_for: [dev, staging, prod]
tests:
  - user-auth-flow
  - api-health-check
  - container-greenlight
---

# Suite: pre-deploy

Tests that must pass before any deploy. Invoked by the pipelines module's
`build/stages/30-test.sh` when mounted, or run directly via
`/suite show pre-deploy`.

**Membership criteria:** anything that, if broken, would cause user-facing
failure within the first 5 minutes of deploy.
```

**Fields:**

| Field | Required | Type | Description |
|---|---|---|---|
| `name` | yes | string | Suite identity. Matches filename. |
| `kind` | yes | const `test-suite` | Stamp discriminator. |
| `suite_kind` | yes | enum | gate / regression / smoke / nightly |
| `runs_for` | yes | array | Which environments this suite gates |
| `tests` | yes | array | Names of test stamps (by `name`, not filename) |

The `tests:` array references test stamps by `name`. Resolution reads the
frontmatter of every file in `tests/stamps/` and finds the one whose
`name` matches. `/suite` owns this resolution.

## Naming

Test stamps use date-sequence naming (same as migrations):

```
YYYYMMDD_NNN_slug.md
```

Examples:

```
20260624_001_user-auth-flow.md
20260624_002_api-health-check.md
20260625_001_container-greenlight.md
```

`NNN` resets per day. The date is when the stamp was **created** (first
added to the registry), not when the test was last modified.

Suite files use plain names: `pre-deploy.md`, `prod-gate.md`, `smoke.md`.
There are few suites and they're long-lived — no date prefix needed.

## The core principle: tasks need tests

**Every completed task should have at least one test stamp that proves it
out.** When the tasks module is mounted, the stamp's `task:` field carries
the `TASK-NNN` id, making the task ↔ test link auditable. When it isn't,
the principle still holds — the stamp just records the test on its own
terms.

This is documented as a rule; hard enforcement (e.g. a done-gate check
that refuses to close a task without a stamp) is opt-in and lives in the
*task's* done-gate, not here. This module supplies the stamp model the
enforcement would read.

## When to write a test stamp

- **Adding a new test:** create the stamp; append a row to `TESTS.md`.
- **Moving a test:** update the `location` and `run_command` fields. Don't
  rename the stamp.
- **Retiring a test:** flip `status: active` → `status: retired`. Leave
  the stamp in place for audit.
- **Quarantining a flaky test:** `status: quarantined`. Suites that
  include it skip-and-warn rather than fail.

Don't create a stamp for trivial tests (a single assertion alongside
obviously-correct code). Stamps are for tests you'd want to find by name
later, or that gate a deploy.

## Suites and the deploy gate

A suite is a named grouping that something *runs as a gate*. The canonical
consumer is the pipelines module's test stage:

- `prod` deploy → uses `tests/suites/prod-gate.md` if present, else
  `pre-deploy.md`.
- everything else → `tests/suites/pre-deploy.md`.

The stage iterates the suite's `tests:` array; for each name it finds the
matching stamp in `tests/stamps/`, extracts `run_command`, and runs it.
Any failure aborts the deploy. Without the pipelines module, the same
contract holds wherever a suite is invoked — the release module's
readiness check, a CI step, or `/suite show <name>` followed by running
the printed commands.

To extend: add new suites and reference them from custom stages or per-env
logic.

## Container projects

Container projects get a special pattern: **green-light** the image before
deploy.

```
tests/container/
├── greenlight.sh        # composes the three below; exit 0 = green-lit
├── validate-image.sh    # static: hadolint Dockerfile, optionally trivy / size budget
├── run-local.sh         # docker run, wait ready, hit health endpoint, tear down
└── check-logs.sh        # parse logs for expected startup, absence of forbidden patterns
```

`greenlight.sh` is wired into `pre-deploy.md` as a regular test (stamp
named `container-greenlight`). When the suite runs, the green-light
scripts execute. All three pass = deploy proceeds.

**Why this matters:** the image proves it can boot, log normally, and
respond to health checks on the build runner before it ever touches an
environment. Image-level bugs (missing entrypoint, broken runtime config,
log-format regression) are caught before any environment damage.

The module seeds these four scripts as **minimal stubs** (they echo and
exit 0). Fill them in for your project:

- `validate-image.sh` — add/remove static scanners (hadolint, trivy, snyk).
- `run-local.sh` — health endpoint path, ready timeout, port mapping.
- `check-logs.sh` — expected startup patterns, forbidden error strings.

If your project doesn't ship images, delete `tests/container/` and drop
`container-greenlight` from your suites.

## Fallback: `tests/scripts/`

Some projects have no native test framework — pure container services,
infrastructure repos, CLIs. For these, write bash/python test scripts in
`tests/scripts/` and stamp them like any other test:

```yaml
---
name: api-health-check
kind: test
test_kind: integration
language: bash
location: tests/scripts/api-health-check.sh
run_command: tests/scripts/api-health-check.sh
created: 2026-06-24
status: active
---
```

This is the lowest-friction way to make a project testable without forcing
a framework decision.

## Reading tests programmatically

Stamps are parseable. Find all active integration tests:

```sh
for f in tests/stamps/*.md; do
  status=$(awk '/^---$/{f++; next} f==1 && /^status:/{sub(/^status:[[:space:]]*/, ""); print; exit}' "$f")
  kind=$(awk '/^---$/{f++; next} f==1 && /^test_kind:/{sub(/^test_kind:[[:space:]]*/, ""); print; exit}' "$f")
  [[ "$status" == "active" && "$kind" == "integration" ]] && echo "$f"
done
```

`/suite` and the pipelines `30-test.sh` use the same parsing pattern.

## The split that makes it portable

- **Element-owned (`content/`)** — this file (the registry + stamp + suite
  model), and the three skills. Identical for every project. Upgrades flow
  in.
- **Project-owned (`seed/`)** — `.claude/test-runner.md` (the actual test
  commands + framework + where tests live), the `tests/` ledger
  (`TESTS.md`, `stamps/`, `suites/`, `scripts/`, `container/`). The project
  fills the runner; the registry accumulates its own history. Never
  overwritten on upgrade.

The single varying concern — *how this project runs its tests and where
they live* — lives in `.claude/test-runner.md`, the test analogue of the
task module's done-gate.

---

**See also:** `.claude/test-runner.md` (the per-project adapter the skills
read), `tests/TESTS.md` (the registry). When the pipelines module is
mounted, its stage docs for how suites gate deploys; when the releases
module is mounted, its release-gate for the "tests green" check.
