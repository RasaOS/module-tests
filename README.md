# RasaOS Module · Tests

**Canonical name:** `rasa.module.tests`
**Repo / folder:** `module-tests`
**Kind:** `module` (canon Spec §6 — *a focused capability that extends a domain or orchestrator, mountable into one or more parents*)
**Contract:** Element Contract v1.3.0
**Version:** 0.1.0
**Status:** Live. Engineering-scoped test module; companion to `rasa.module.releases`.

## What this is

A portable test-management capability that mounts into **any** domain or
orchestrator. It is the test system distilled out of `rasa.domain.code` —
the `TESTS.md` registry, the test + suite stamp models, the named-suite
gate model, the container green-light pattern, and the "tasks need tests"
rule — with the one genuinely per-project concern pulled out into a
project-defined **test-runner**.

```
tests/stamps/*.md  →  tests/suites/*.md (gates)  →  /test runs them via .claude/test-runner.md
       ↑ /test writes stamps + appends tests/TESTS.md      ↑ the project declares HOW to run
```

## Engineering-scoped, with one seam

Like `rasa.module.releases`, this module is **frankly engineering-shaped**
— it speaks test suites, stamps, frameworks, coverage, and container
tests, because test management *is* that. What it refuses to hardcode is
the slice that genuinely varies between engineering projects:

- **The actual test command(s)** per layer — unit / integration / e2e /
  container.
- **The framework + where tests physically live** — XCTest in Xcode, jest
  alongside source, pytest in `tests/`, etc.

Both live in the project-owned **`.claude/test-runner.md`** (seeded
`skip-if-exists`), the test analogue of the task module's done-gate.
**The module never moves your tests — it references them via stamps.**

## The test-runner — how it adapts per project

`/test` reads `.claude/test-runner.md` to learn how to run tests:

- **Web** → `npx vitest run` + `npx playwright test`.
- **iOS** → `xcodebuild test -scheme App -only-testing:AppTests`.
- **Python** → `pytest tests/unit` + `pytest tests/integration`.
- **Container** → `bash tests/container/greenlight.sh`.

`test-rules.md` references the runner; the registry, stamps, and suite
model stay identical everywhere.

## Plays well with its siblings (soft references)

- **`rasa.module.tasks`** — a stamp's `task:` field carries the `TASK-NNN`
  id it proves out; blank without it.
- **`rasa.module.pipelines`** — a suite is the gate `30-test.sh` runs; a
  standalone grouping without it.
- **`rasa.module.releases`** — the release-gate's "tests green" check can
  run a named suite; a raw command without it.

Every cross-reference is a convention that degrades gracefully — no hard
dependency.

## Install / mount

A parent domain or orchestrator opts in via its own `rasa.json`:

```json
"requires": {
  "elements": [
    { "name": "rasa.module.tests", "version": ">=0.1.0" }
  ]
}
```

The kernel resolver pulls it in dependency order; the declarative install
applies `element.files[]` + `seed.files[]`. For local install testing,
`bin/init <target-dir>` copies the content per the manifest. See
[`content/README.md`](content/README.md) for the full file-by-file map.

## Layout

- `content/test-rules.md` — the test spine (Element-owned).
- `content/skills/` — `/test`, `/tests`, `/suite`.
- `seed/test-runner.md.template` — the per-project framework + command adapter.
- `seed/tests/` — the project-owned ledger scaffold (`TESTS.md`, `stamps/`,
  `suites/`, `scripts/`, `container/` stubs).
- `bin/init`, `bin/check-manifest` — the canonical installer + manifest checker.

## See also

- `~/rAI/rasa-os/elements/domain-code/` — the engineering domain this was distilled from (keeps its own inline test content).
- `~/rAI/rasa-os/elements/module-releases/` — the sibling module; the shape this follows.
- Canon Spec §6 — the `module` kind.
- `~/rAI/rasa-os/elements/REGISTRY.md` — live Element registry.
