# CLAUDE.md — `rasa.module.tests`

> **Who you are (SA-025).** `rasa.module.tests` — the RasaOS module for tests. Substrate: **RasaOS**; role: **module**. On install `bin/init` renders this into `.claude/rasa-identity.md`; `/whoami` composes the full identity with the project's deployment layer.


Per-repo working contract for Claude sessions opened inside this folder.
Extends `~/.claude/CLAUDE.md` and the workspace `~/rAI/rasa-os/CLAUDE.md`
(the `rasa.tenant.rasaos` tenant's contract); does not override them.

## What you are when you're in this folder

You are working on **`rasa.module.tests`** — an engineering-scoped
`module`-kind Element: the test-management capability distilled out of
`rasa.domain.code` and reshaped so it mounts into any parent domain or
orchestrator. It is one of four engineering modules distilled together
(releases, pipelines, tests, jobs), companion to `rasa.module.releases`
and sibling to the first module, `rasa.module.tasks`.

A `module` (canon Spec §6) is "a focused capability that extends a domain
or orchestrator, mountable into one or more parents." Parents pull it in
via their own `requires.elements[]`.

## The load-bearing idea: the test-runner

This module is deliberately **engineering-shaped** — test suites, stamps,
frameworks, coverage, and container tests are all fair game (test
management *is* that). The discipline is to not hardcode the slice that
varies **between engineering projects**:

1. **The actual test command(s)** — per layer (unit / integration / e2e /
   container).
2. **The framework + where tests physically live** — XCTest / jest /
   pytest / a bash script, in the native location.

Both live in the project-owned `.claude/test-runner.md` (seeded
`skip-if-exists`). `content/` references the runner; it hardcodes neither.

If you find yourself about to bake `npm test` / `xcodebuild` / `pytest` /
a specific framework / a specific test path into `content/`, **stop** —
that belongs in the test-runner.

## The other load-bearing rule: don't move the tests

domain-code's principle travels with this module: **the module never moves
your tests — it references them via stamps.** Tests live where their
native framework wants them (XCTest in Xcode, jest alongside source, pytest
in `tests/`). A stamp under `tests/stamps/` records *where a test is and
how to run it*; the test source is not relocated. If you ever feel the urge
to gather tests into a module-owned directory, that's the wrong instinct —
the stamp is the index, not the home.

## Soft cross-references — keep them soft

This module names its siblings (`module.tasks` for `TASK-NNN` ids on
stamps, `module.pipelines` for the deploy test stage, `module.releases`
for the "tests green" readiness suite). Every such reference is a
**convention that degrades gracefully** — present-if-mounted,
freeform-if-absent. Do **not** turn a soft reference into a hard
`requires.elements[]` dependency: a test module that can't stamp a test
without the tasks module mounted has failed its one job.

## Source of truth

- **`~/rAI/rasa-os/canon/`** — authoritative. Spec §6 defines the
  `module` kind; ELEMENT_CONTRACT.md §7 defines the install policies; the
  schema enforces that only `module` may declare `requires.parent_kind`.
- **`content/test-rules.md`** — the test spine. The contract for the
  registry, stamps, and suites in any consuming project.
- **`content/README.md`** — what installs where, Element- vs project-
  owned.
- **`rasa.json`** — the formal declaration + install manifest.

## Don'ts

- **Don't re-couple the spine to one project's framework.** No
  `npm`/`xcodebuild`/`pytest`/specific-test-path assumptions in
  `content/`. They go in the test-runner.
- **Don't move or relocate the project's actual tests.** The module
  references tests via stamps; it never gathers, copies, or relocates the
  test source. Tests stay where their framework wants them.
- **Don't harden a soft reference into a hard dependency.** Siblings
  (`module.tasks` / `pipelines` / `releases`) are conveniences, not
  requirements.
- **Don't claim paths a parent owns.** A module mounts under a parent that
  already has its own `CLAUDE.md`, output styles, etc. This Element seeds
  only what is test-specific (`test-runner.md`, the `tests/` ledger).
- **Don't `bin/init` this Element into itself.** `content/` is the source;
  copying it into this repo's `.claude/` would duplicate it.
- **Don't bake live test rules into the container stubs.** They ship as
  no-op stubs (echo + exit 0) on purpose — a non-container project installs
  cleanly, a container project fills them in deliberately.
- **Don't push from the Cowork sandbox.** Local commit + tag only; the
  user pushes from their machine (workspace rule).

## How a version bump works

- **Patch (0.1.0 → 0.1.1)** — wording fix, template clarification,
  `bin/*` bug fix. No structural change.
- **Minor (0.1.x → 0.2.0)** — new skill, new seed file, a new stamp field,
  a new capability. Parents may adopt; not breaking.
- **Major (0.x.x → 1.0.0)** — first stable lock-down, or a breaking change
  to the stamp model / registry format / install shape after 1.0. Parents
  REQUIRED to migrate.

Each bump: edit `VERSION` + `rasa.json#version`, write a CHANGELOG entry,
run `bin/check-manifest`, commit + tag. Add a row to
`~/rAI/rasa-os/elements/CHANGELOG.md` (track #2) and update
`~/rAI/rasa-os/elements/REGISTRY.md`.

## What success looks like

- An engineering project can mount this module, fill one
  `test-runner.md`, and run the full test lifecycle — write a stamp, run
  the layer, group into a suite, gate a deploy — with no edits to
  `content/`.
- `rasa.domain.code` could, in time, consume this module + the releases/
  pipelines modules instead of carrying the whole test/CI system inline —
  the distillation proving itself in reverse.
