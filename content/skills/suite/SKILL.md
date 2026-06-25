---
name: suite
description: Manage named test suites — the groupings under tests/suites/ that gate pipeline stages and release readiness. Create a suite, list suites, show a suite's resolved members + run commands, and add/remove a test stamp from a suite. Operates on tests/suites/*.md; resolves member names against tests/stamps/. Does not run tests (that's /test) — it manages membership. Triggered when the user wants to manage groupings — e.g. "/suite", "/suite create prod-gate", "/suite show pre-deploy", "/suite add user-auth-flow to pre-deploy", "/suite remove flaky-test from smoke".
---

# /suite — manage named test suites

The focused mutator for suite membership. A **suite** is the named
grouping that something runs as a gate — a pipeline test stage, a release
readiness check, a CI step. This skill creates suites, lists them, shows a
suite's resolved members, and adds/removes a stamp from a suite. It does
**not** run tests — that's `/test`.

Small skills do one thing well. This skill manages suite files
(`tests/suites/*.md`) and their `tests:` membership arrays. The
authoritative format is in `.claude/test-rules.md` → "Stamp: `test-suite`"
and "Suites and the deploy gate."

## Behavior contract

- **Operate on `tests/suites/*.md`.** Resolve member names against
  `tests/stamps/` (by the stamp's `name` field, not its filename).
- **A suite member is a stamp `name`, not a filename.** Adding
  `user-auth-flow` means the suite's `tests:` array gains `user-auth-flow`;
  resolution finds the stamp whose `name: user-auth-flow`.
- **Validate on add (soft, but loud).** When adding a name, check a stamp
  with that `name` exists in `tests/stamps/`. If none, **warn** and ask
  whether to add it anyway (it may be a stamp you're about to write) — do
  not silently add a dangling reference.
- **Warn on sidelined members.** If a member resolves to a `quarantined`
  or `retired` stamp, surface it — a suite gating on a sidelined test is
  usually a mistake.
- **Idempotency by name.** Adding a name already in the array is a no-op
  ("already in suite"). Removing a name not in the array is a no-op
  ("not in suite").
- **Preserve order on add.** Append at the bottom of the `tests:` array —
  suites run in array order, fast tests first by convention; let the user
  reorder by hand if they care.
- **Never run a test.** This skill edits membership; verifying the suite
  passes is `/test` (or the pipeline stage). Never auto-commit — changes
  sit in the working tree.

## Operations

### Operation 1 — List (`/suite`, `/suite list`)

Render every suite in `tests/suites/`: `name`, `suite_kind`, `runs_for`,
member count. One line each. Close with the total.

### Operation 2 — Show (`/suite show <name>`)

Render the suite in full: `suite_kind`, `runs_for`, and the member list —
each name resolved to its stamp with `test_kind`, `status`, and
`run_command`. Flag dangling members (no stamp) and sidelined members
(quarantined / retired). This is the view you read before wiring the suite
into a gate; the printed `run_command`s are exactly what a stage would
run.

### Operation 3 — Create (`/suite create <name> [--kind gate]`)

Create `tests/suites/<name>.md` with frontmatter (`name`, `kind:
test-suite`, `suite_kind` defaulting to `gate`, `runs_for` defaulting to
`[dev, staging, prod]`, `tests: []`) and a body stub describing membership
criteria. If the file already exists, **stop** — don't clobber. Point the
user at `/suite add` to populate it.

### Operation 4 — Add (`/suite add <test-name> to <suite-name>`)

1. Confirm `tests/suites/<suite-name>.md` exists (else suggest `/suite
   create`).
2. Resolve `<test-name>` against `tests/stamps/`. If no stamp matches,
   warn and confirm before adding a dangling reference.
3. If already in the array, exit cleanly ("already in suite").
4. Append `<test-name>` to the `tests:` array. Render a one-line
   confirmation: `→ Added user-auth-flow to pre-deploy (now 6 tests).`

### Operation 5 — Remove (`/suite remove <test-name> from <suite-name>`)

1. Confirm the suite exists.
2. If `<test-name>` isn't in the array, exit cleanly ("not in suite").
3. Remove it. Render: `→ Removed flaky-test from smoke (now 2 tests).`

## Soft cross-references

A suite is the seam where this module meets its siblings:

- **`rasa.module.pipelines`** — `build/stages/30-test.sh` selects a suite
  by environment and runs its members. `/suite show` prints exactly what
  that stage will run.
- **`rasa.module.releases`** — the release-gate's "tests green" check can
  name a suite (e.g. `prod-gate`) instead of a raw command.

Both are conventions: a suite is a runnable grouping on its own, with or
without those modules mounted.

## When NOT to use this skill

- **Running the tests in a suite** → `/test` (or the pipeline stage).
- **Writing a test or its stamp** → `/test`.
- **Just looking** → `/tests` (read-only registry viewer) or `/suite show`.

## What "done" looks like

A `tests/suites/<name>.md` created or its `tests:` array updated,
uncommitted, with every member name resolving to a real stamp (or a
deliberately-acknowledged dangling reference). One short confirmation line.
Re-running an add/remove for the same name changes nothing.
