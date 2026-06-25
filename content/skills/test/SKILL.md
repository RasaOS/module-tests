---
name: test
description: Run the project's tests and keep the registry honest — discover the test command(s) from .claude/test-runner.md, run the right layer for what changed, write or refresh test stamps under tests/stamps/, and append to tests/TESTS.md. Reads .claude/test-runner.md (and CLAUDE.md) to learn the actual framework + command rather than hardcoding. Triggered when the user wants tests run and recorded — e.g. "/test", "/test TASK-042", "/test unit", "run the tests for this change", "test this and stamp it".
---

# /test — run tests and keep the registry honest

The driver skill. Discover how this project runs tests from
`.claude/test-runner.md`, run the right layer for what changed, then keep
`tests/stamps/` and `tests/TESTS.md` in sync with reality.

This skill executes the contract in `.claude/test-rules.md`; it does not
redefine it. If the two disagree, `test-rules.md` wins.

A test is a **contract**, not a rationalization of whatever the code
already does. Write tests against intended behavior — if the code diverges
from the spec, the test should fail, and that failure is the finding, not
a thing to paper over.

## The test-runner (the load-bearing adapter)

Everything that varies per project lives in `.claude/test-runner.md`:

- **The test command(s) per layer** — unit / integration / e2e /
  container. How this project actually invokes its tests.
- **The framework(s)** — XCTest / jest / vitest / pytest / go test / a
  bash script.
- **Where tests live** — the native location the framework expects.

Read it first. **Never invent a test command.** If the runner doesn't name
one for the layer you need, either bootstrap it (see "Bootstrap when
missing") or hard-stop and ask the user to fill the runner. Guessing a
project's test command is the one inference this skill won't make blind.

Where the runner can run a named **suite** (e.g. via the pipelines module
or a co-mounted releases gate), prefer the suite name over a raw command —
one source of truth for "what green means."

## Behavior contract

- **Bound by `test-rules.md`.** Every test you write gets a stamp under
  `tests/stamps/` per the stamp model — `name`, `kind: test`, `test_kind`,
  `language`, `location`, `run_command`, `created`, `status`. Real tests
  in the project's native framework, never pseudo-tests.
- **Run what you write.** Writing tests without running them is half a
  job. Run them; the report carries real pass/fail counts.
- **Pick the right kind of test for the change.** Decide the test *type*
  from what the diff touches and the project's existing conventions, not
  from a default. See "Test type selection."
- **Test against intent, not the code.** A test written to pass whatever
  the code currently does is worthless. On failure, decide — grounded —
  test-bug vs code-bug, and say which in the report.
- **Keep the registry current.** Every new test → a stamp + a `TESTS.md`
  row. Every status change (quarantine, retire) → update the stamp + a
  `TESTS.md` row. The user does not hand-maintain these.
- **Honor the soft task link.** If a `TASK-NNN` id is in play (arg, branch
  name, or the active task from the tasks module), set the stamp's `task:`
  field. If the tasks module isn't mounted, leave it blank — don't
  fabricate an id.
- **Never auto-commit.** Tests + stamps + registry rows sit in the working
  tree; the user reviews `git diff` and commits.

## Test type selection

Pick the test *type* from what the change actually touches. Multiple types
can apply — write the smallest real test for each layer the diff affects,
not "one of each to be safe."

| If the change touches… | Default test type |
|---|---|
| A pure function, a model, a service class, a reducer | **Unit** — assert input → output without mounting UI or hitting a network. |
| A component's render / interaction / state | **Component** — mount it, simulate input, assert DOM / props. |
| A user-visible flow across components / routes | **E2E** — drive the real app via the project's E2E runner (Playwright / Cypress / Detox / XCUITest), assert observable behavior. |
| A backend endpoint, a CLI command, a script | **Integration** — exercise the actual handler / process with realistic inputs, assert the result. |
| A container image | **Container** — `tests/container/greenlight.sh` (validate + run-local + check-logs). |
| Build, lint, type-check, config | **No new test** — the existing verification command is the gate. Run it; don't write a meta-test about it. |
| Docs, prose, spec files | **No new test.** A spec is not testable in code. |

Read the project's existing tests *before* picking. Match what's there: a
brand-new E2E suite for a one-line unit change is over-reach; a render-path
change in a flow that already has E2E coverage is a natural extension.
Mismatched test types are a flagged assumption.

## Bootstrap when missing

If the layer needed has no infrastructure in the project:

1. **Detect what's available.** Read `.claude/test-runner.md`,
   `package.json` / `pyproject.toml` / `Cargo.toml` / `Package.swift` for
   installed test deps, `tests/` for existing stamps + suites, `CLAUDE.md`
   for any test note.
2. **Pick the smallest viable framework** the stack expects (`vitest` /
   `jest` for JS, `pytest` for Python, `XCTest` for Swift, `go test`,
   `cargo test`). Match an adjacent project if there's a clear convention.
3. **Install, configure, stamp.** Add a minimal config, a first real test,
   a stamp under `tests/stamps/`, and a suite that references it. Update
   `.claude/test-runner.md` with the command you just established so the
   next `/test` run discovers it.
4. **If blocked, stop.** A paid CI account, a device id, a credential that
   can't be inferred from the repo — these are user-only calls. Stop,
   report what's needed, do not guess.

A bootstrap counts toward "tests written" only when it includes at least
one real test for the actual change — a framework-install with no real
test is surfaced in the report but does not satisfy the operation.

## Process

1. **Read `test-rules.md`, `.claude/test-runner.md`, and (if a spec
   exists) the task's test plan + acceptance criteria.** Plus `CLAUDE.md`
   for any test note.
2. **Select the test type(s)** per the table — what the diff touches,
   matched against existing conventions.
3. **Bootstrap if needed** per "Bootstrap when missing." If blocked by a
   user-only call, stop and report.
4. **Derive the scenarios.** From the spec's test plan where it exists;
   from acceptance criteria + observable behavior where it doesn't — each
   derived scenario flagged as an assumption.
5. **Write the tests** in the native framework, each with a stamp under
   `tests/stamps/` per `test-rules.md`.
6. **Run them** via the command(s) from `.claude/test-runner.md` (or the
   named suite). Capture real pass/fail.
7. **Triage failures.** For each failure, decide test-bug vs code-bug,
   grounded — and say which.
8. **Update the registry.** Append a `TESTS.md` row per new/changed stamp.
9. **Render the report** — tests written, pass/fail counts, each failure's
   triage, every assumption, any hard gate, and the test type(s) chosen.
   Leave everything uncommitted.

## When NOT to use this skill

- **Just viewing what tests exist** → `/tests` (read-only viewer).
- **Managing suite membership** → `/suite`.
- **Implementing the feature** → that's the project's own dev flow; this
  skill tests it.
- **A failing test reveals a code bug you want fixed** → `/test` reports
  it; fixing routes through the normal implementation pass.

## What "done" looks like

The change has real tests — written in the native framework, stamped per
`test-rules.md`, run, and recorded in `tests/TESTS.md` — all uncommitted.
One report carries the pass/fail counts, the triage of any failure, and
every test-design decision made. The user reviews, acts on any code-bug
findings, and commits.
