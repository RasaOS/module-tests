# `rasa.module.tests` — content

This is what the module ships. It is the portable test-management
capability distilled from `rasa.domain.code`, with the one thing that
varies per project — *the actual test command(s), the framework, and where
tests live* — pulled out into a project-owned `test-runner.md`.

## What installs where

| Source | Installs to | Policy | Owner |
|---|---|---|---|
| `content/test-rules.md` | `.claude/test-rules.md` | file-replace | Element (refreshed on upgrade) |
| `content/skills/{test,tests,suite}/` | `.claude/skills/` | directory-mirror | Element |
| `seed/test-runner.md.template` | `.claude/test-runner.md` | skip-if-exists | **Project** (you fill it) |
| `seed/tests/TESTS.md.template` | `tests/TESTS.md` | skip-if-exists | Project |
| `seed/tests/stamps/.gitkeep` | `tests/stamps/.gitkeep` | skip-if-exists | Project |
| `seed/tests/suites/{pre-deploy,prod-gate,smoke}.md.template` | `tests/suites/*.md` | skip-if-exists | Project |
| `seed/tests/scripts/.gitkeep` | `tests/scripts/.gitkeep` | skip-if-exists | Project |
| `seed/tests/container/{greenlight,validate-image,run-local,check-logs}.sh.template` | `tests/container/*.sh` | skip-if-exists | Project |
| `seed/rasa.lock.json.template` | `.claude/rasa.lock.json` | init-only-with-sha | Project |

## The split that makes it portable

- **Element-owned (`content/`)** — `test-rules.md` (the registry + stamp
  model + suite model + container discipline + "tasks need tests" rule)
  and the three skills. Identical for every engineering project. Upgrades
  flow in.
- **Project-owned (`seed/`)** — `.claude/test-runner.md` (the actual test
  commands, the framework, where tests live) and the `tests/` ledger
  (`TESTS.md`, `stamps/`, `suites/`, `scripts/`, `container/`). The project
  fills the runner; the registry accumulates its own stamps and real
  scripts. Never overwritten on upgrade.

The single varying concern — *how this project runs its tests and where
they live* — lives in `.claude/test-runner.md`, the test analogue of the
task module's done-gate. **The module never moves your tests; it
references them via stamps.**

## Soft cross-references (siblings, not dependencies)

Every cross-module reference is a convention that degrades gracefully:

- **`rasa.module.tasks`** — a test stamp's `task:` field carries the
  `TASK-NNN` id it was born from ("tasks need tests"); without it, leave
  `task:` blank.
- **`rasa.module.pipelines`** — a suite is the gate `build/stages/30-test.sh`
  invokes; without it, a suite is still a runnable grouping (`/suite show`
  prints the commands).
- **`rasa.module.releases`** — the release-gate's "tests green" check can
  run a named suite; without it, suites gate whatever invokes them.

## Mounting into a parent

`rasa.module.tests` is a `module` (canon Spec §6): a focused capability
mountable into a parent `domain` or `orchestrator`. A parent opts in via
its own `rasa.json`:

```json
"requires": {
  "elements": [
    { "name": "rasa.module.tests", "version": ">=0.1.0" }
  ]
}
```

The kernel resolver pulls it in dependency order; `bin/init` installs its
`content/` + `seed/` per the table above.

## Skills

- **`/test`** — the driver: discover the test command from
  `.claude/test-runner.md`, run the right layer for what changed, write or
  refresh stamps, append to `TESTS.md`. Uncommitted.
- **`/tests`** — read + render the registry: stamps by status, suites with
  member counts, recent activity. Read-only.
- **`/suite`** — manage named suites: create, list, show resolved members,
  add/remove a stamp from a suite. Manages membership; does not run tests.

## See also

- `content/test-rules.md` — the test spine (the contract).
- `seed/test-runner.md.template` — the per-project framework + command
  adapter.
- `~/rAI/rasa-os/elements/module-releases/` — the sibling module; same
  shape, release lifecycle.
- `~/rAI/rasa-os/elements/domain-code/` — the engineering domain this was
  distilled from (keeps its own inline test content).
- Canon Spec §6 — the `module` kind definition.
