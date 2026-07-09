# CHANGELOG — `rasa.module.tests`

Reverse-chronological. Each entry is a version bump.

---

## 0.1.3 — 2026-07-09

### Element identity layer (canon SA-025)

- Added `rasa.identity` ("the RasaOS module for tests"); `bin/init` generates `.claude/rasa-identity.md` from it every install + stamps project-owned `.claude/rasa-deployment.md`; ships `/whoami`; CLAUDE.md "Who you are" header.

## 0.1.2 — 2026-07-09

### Added generic `/sync` + `/promote` + `/kit`-aware `bin/init` (canon SA-024)

- `bin/init` now clones the Element source into `<project>/kit/<element>/`; `/sync` smart-pulls upstream, `/promote` smart-pushes local edits back upstream (both directory-mirror → installed into consumers).

## 0.1.1 — 2026-07-09

### `parent_kind` → `[domain, tenant]` (canon SA-023)

- The `orchestrator` kind was folded into `tenant`; this module now mounts into a tenant or a domain (`requires.parent_kind: ["domain", "tenant"]`, was `["domain", "orchestrator"]`).

## 0.1.0 — 2026-06-24 — INITIAL

**Engineering-scoped test module — one of four (releases, pipelines,
tests, jobs) distilled together from `rasa.domain.code`.** A portable
test-management capability reshaped to mount into any parent domain or
orchestrator. Companion to `rasa.module.releases`; same shape.

### What it is

- **Kind:** `module` (canon Spec §6) — opt-in, mountable into a parent
  `domain` or `orchestrator` via the parent's `requires.elements[]`.
  `requires.parent_kind: [domain, orchestrator]`.
- **Contract:** Element Contract v1.3.0. `bin/check-manifest` GREEN;
  conforms to `RasaOS/schema` v0.1.0.

### Distilled from `rasa.domain.code`

The portable test core that travels:

- **Registry** — `tests/TESTS.md`: a dated, append-only log of stamp
  creations + status changes. (Generalized from domain-code's `tests/`
  scaffold so the module stands alone.)
- **Stamp models** — `test` (one test: `name`, `test_kind`, `language`,
  `location`, `run_command`, `task`, `status`, `tags`) and `test-suite`
  (a grouping: `suite_kind`, `runs_for`, `tests[]`). Date-sequence naming
  `YYYYMMDD_NNN_slug.md`.
- **Suite gate model** — named groupings (`pre-deploy`, `prod-gate`,
  `smoke`) that gate a deploy stage or a release readiness check.
- **Container green-light** — `tests/container/{greenlight,validate-image,
  run-local,check-logs}.sh`, seeded as no-op stubs that exit 0; the
  `container-greenlight` stamp wires them into a suite.
- **"Tasks need tests"** — every completed task should carry at least one
  test stamp; the stamp's `task:` field holds the soft `TASK-NNN` link.
- **Skills** — `/test` (run + record, distilled from domain-code's
  `auto-test`), `/tests` (read+render the registry; net-new viewer
  paralleling the releases module's `/releases`), `/suite` (manage suite
  membership; the focused mutator paralleling `/release-add`).

### The test-runner (the load-bearing adapter)

Per the user's "engineering-scoped + seams" decision, the module keeps
engineering vocabulary (suites, stamps, frameworks, coverage, container
tests) but delegates the one genuinely per-project concern to a
project-owned adapter:

- `.claude/test-runner.md` (seeded `skip-if-exists`) declares the actual
  test command(s) per layer (unit/integration/e2e/container), the
  framework(s), and where tests physically live. `/test` reads it to learn
  how to *run* tests and hard-stops (or offers to bootstrap) if a needed
  layer is unset. Ships with a minimum-honest default + commented
  web(jest) / iOS(XCTest) / python(pytest) / container examples. The test
  analogue of `module.tasks`' done-gate and `module.releases`'
  release-gate. **The module never moves the project's tests — it
  references them via stamps.**

### Soft cross-references (siblings, not dependencies)

- `module.tasks` → `TASK-NNN` ids on test stamps ("tasks need tests"; blank
  without it).
- `module.pipelines` → suites are the gates `build/stages/30-test.sh`
  invokes (standalone groupings without it).
- `module.releases` → the release-gate's "tests green" check can run a
  named suite (raw command without it).

All present-if-mounted, graceful-if-absent. No hard `requires.elements[]`.

### Install shape

- **Element-owned (`element.files[]`, refreshed on upgrade):**
  `test-rules.md`, `skills/{test,tests,suite}/`.
- **Project-owned (`seed.files[]`, `skip-if-exists`):** `test-runner.md`,
  the `tests/` ledger (`TESTS.md`, `stamps/.gitkeep`,
  `suites/{pre-deploy,prod-gate,smoke}.md`, `scripts/.gitkeep`,
  `container/{greenlight,validate-image,run-local,check-logs}.sh`), and the
  stamped `rasa.lock.json`. Registered file-by-file in `seed.files[]`
  because `bin/init` applies seed entries individually (no directory
  mirror).

### Provenance / decisions

- Source: `rasa.domain.code` v0.42.0 `content/test-rules.md`,
  `content/stamps.md`, the `content/tests/` scaffold, and the `auto-test`
  skill. `domain-code` keeps its engineering-specific test content inline;
  it may later consume this module.
- **Boundary decision:** the module owns *structure* (registry, stamps,
  suites) and *discipline*; the project owns *the test command, the
  framework, and where tests live*. domain-code's principle holds — "the
  kit never moves your tests; it references them via stamps."
- **Container scripts ship as no-op stubs** (echo + exit 0) rather than the
  full domain-code implementations, so a non-container project installs
  cleanly and a container project fills them in deliberately.
