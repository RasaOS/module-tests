---
name: tests
description: Read and render the test registry — the stamps under tests/stamps/, the named suites under tests/suites/, and recent activity from tests/TESTS.md, with at-a-glance status (active / quarantined / retired). Read-only; renders a clean view, never runs tests and never mutates the registry. Triggered when the user wants to see test state — e.g. "/tests", "what tests do we have?", "show the test registry", "which tests are quarantined?", "what's in the pre-deploy suite?".
---

# /tests — view the test registry

Read + render the test registry. The read-side companion to `/test` (run +
record) and `/suite` (manage groupings). This skill **never runs a test
and never mutates** the registry — it parses and presents.

The authoritative format is in `.claude/test-rules.md` → "Stamps" and "The
registry." If this skill and that file disagree about the format,
`test-rules.md` wins.

## Behavior contract

- **Read-only.** Never edit a stamp, a suite, or `tests/TESTS.md`. Never
  run a test command. To run + record, hand off to `/test`; to change
  suite membership, hand off to `/suite`.
- **Read state first.** Always read the current `tests/stamps/`,
  `tests/suites/`, and `tests/TESTS.md` before rendering. If `tests/`
  doesn't exist, say so and point at `/test` (which seeds it) — don't
  fabricate a registry.
- **Default view: status rollup + recent activity.** Render the stamp
  count by status, the suites with their member counts, and the most
  recent N `TESTS.md` rows (default 5). On request, render a single test,
  a single suite, or the full inventory.

## Operations

### Operation 1 — Default render (no arg)

1. Parse every stamp in `tests/stamps/` (frontmatter: `name`, `test_kind`,
   `status`, `task`).
2. Parse every suite in `tests/suites/` (frontmatter: `name`,
   `suite_kind`, `tests[]`).
3. Read the tail of `tests/TESTS.md`.
4. Render:

```
🧪  TESTS  ·  18 stamped   (15 active · 2 quarantined · 1 retired)

    by kind:  unit 9 · integration 4 · e2e 2 · container 1
    linked:   12 of 18 carry a TASK-NNN

────────────────────────────────────────────────

📦  SUITES

    pre-deploy   (gate)       6 tests   runs_for: dev, staging, prod
    prod-gate    (gate)       9 tests   runs_for: prod
    smoke        (smoke)      3 tests   runs_for: dev

────────────────────────────────────────────────

🕐  RECENT  (tests/TESTS.md)

    2026-06-24  + user-auth-flow         (unit, TASK-042)
    2026-06-24  + api-health-check       (integration)
    2026-06-23  ~ legacy-export  active → quarantined
```

Close with a one-line summary: `18 tests (15 active). 3 suites. Last
change: 2026-06-24.`

### Operation 2 — Single test (`/tests user-auth-flow`)

Render that one stamp in full: frontmatter (kind, language, location,
run_command, task, status, tags) and the body (what it covers, why it
matters, which suites include it — resolved by scanning suite `tests:`
arrays for its `name`).

### Operation 3 — Single suite (`/tests --suite pre-deploy`)

Render the suite: `suite_kind`, `runs_for`, and the member list — each
member resolved to its stamp with its `test_kind`, `status`, and
`run_command`. Flag any member name that resolves to **no** stamp (a
dangling reference) and any member whose stamp is `quarantined` or
`retired` (a suite that gates on a sidelined test).

### Operation 4 — Full inventory (`/tests --all`)

Render every stamp grouped by `test_kind`, newest first, in the compact
one-line form above.

### Operation 5 — Drift check (`/tests --check`)

Light read-only sanity pass (does not fix anything — that's `/test` /
`/suite`):

- Every suite member `name` resolves to a stamp in `tests/stamps/`
  (dangling references listed).
- No stamp filename `slug` disagrees with its `name` field.
- No suite gates on a `retired` test.
- Each `active` stamp has a `run_command`.

Report anomalies as a short list. Fixing routes through `/test` (stamps)
and `/suite` (membership).

## When NOT to use this skill

- **Running tests / writing stamps** → `/test`.
- **Adding or removing suite members** → `/suite`.
- **Editing a stamp by hand** → just edit the file; this skill is a
  viewer.

## What "done" looks like

A clean rendered view of the test registry in chat, and an unchanged
`tests/` tree on disk.
