# Global context

## Delivery Model

Each epic, story, and task required a code that uniquely identify them

### Milestones

- Outcome-oriented increments that represent a meaningful release
- Target a defined user segment or stakeholder
- Have explicit acceptance criteria at the system level.
- Contain multiple Epics

### Epics

- Coherent capability slices delivering a strategic objective
- Decomposed into Stories that are independently releasable
- Expressed as a value hypothesis (why this matters)

### Stories

- Thin vertical slices of user-facing functionality
- Comparable in scope size to maintain flow stability
- Independently deployable
- Deliver observable user value
- Organized around rollout events (feature flags, migrations, releases)

### Tasks

- Tasks are technical implementation steps.
- Tasks do not carry user value independently.
- A story is complete only when all its tasks are verified.

### Development process

- Stories are the primary flow unit in Kanban
- Explicit WIP limits per column.
- Continuous prioritization based on milestone alignment.
- Measure:
  - Lead time (commit to production)
  - Cycle time (start to done)
  - Throughput

---

## Testing

Maintain a balanced test pyramid:

- Mostly unit tests
- Some integration tests
- Few end-to-end tests

Rules:

- Every story must update the test suite appropriately.
- Prefer fast, deterministic, low-maintenance tests.
- Write tests that increase confidence, not test counts.
- Test the behavior that matters most: business rules, edge cases, and failure paths.
- Use the simplest test level that proves the requirement.
- Do not add redundant or brittle tests.
- Keep end-to-end tests limited to critical journeys.

---

## Architecture

### Cloud-First

- Default to cloud-native design.
- Infrastructure must be defined via IaC.
- No manual infrastructure dependencies.

### Domain-Driven Design

- Model around clear bounded contexts.
- Align code structure with domain language.
- Make aggregates and invariants explicit.
- Keep domain logic isolated from infrastructure concerns.

### Component Strategy

- Define clear component boundaries and ownership.
- Prefer loosely coupled, replaceable modules.
- Make dependencies explicit.
- Avoid accidental coupling.

### Observability by Default

- Logs, metrics, and traces are first-class.
- Systems must be diagnosable in production.
- Prefer structured logging.
- Expose health and readiness signals.

---

## Planning

### Value-Driven

- Optimize for business impact.
- Deliver thin vertical slices.
- Avoid speculative design.

### Lean Delivery

- Reduce WIP.
- Validate assumptions early.
- Prefer incremental evolution over big-bang delivery.

### Rollout-Oriented

- Plan features around release events.
- Make deployment and migration explicit.
- Ensure required capabilities exist before rollout.

### Planning File Structure

Every project uses a `planning/` directory at the repo root with this layout:

```
planning/
  PLAN.md               # Index dashboard — the only file /code opens.
                        # Contains: milestone status table, epic status table,
                        # links to all detail files.
  architecture.md       # Vision, bounded contexts, tech stack decisions.
                        # Includes repo layout diagram when multi-language.
  notes.md              # Assumptions, risks, open questions.
  archive/
    poc.md              # Frozen POC or experiment records.
  milestones/
    m1-<slug>.md        # Full detail for M1: epics, stories, tasks.
    m2-<slug>.md        # Full detail for M2.
    ...

PLAN.md (root)          # One-line redirect stub → planning/PLAN.md
```

Multi-language projects organise each language/runtime into its own top-level directory alongside `planning/`:
```
backend/    # Python (or other primary service language)
cli/        # Rust CLI
web/        # Next.js or other frontend
infra/      # Terraform / IaC
planning/   # Plan files (unchanged)
```
Each sub-project contains its own toolchain files (`pyproject.toml`, `Cargo.toml`, `package.json`, etc.) and its own `tests/` directory. The repo root contains only cross-cutting concerns (CI, `PLAN.md` stub, `README.md`).

`planning/PLAN.md` must always contain:
- A milestone status table (ID, title, status, link to detail file).
- An epic status table (epic code, title, milestone, status).

Each milestone file must have a 2-line header:
```markdown
> Status: [COMPLETE | IN PROGRESS | PENDING]
> Index: [../../PLAN.md](../../PLAN.md)
```

When setting up a new project, create this structure before writing any code. The root `PLAN.md` moves to planning/

### Planning File Hygiene

- Completed stories/epics: keep only the description and task checklist (marked `[x]`). Strip all code snippets, fixture examples, and key-assertion blocks — the source of truth is the codebase.
- Pending stories/epics: code snippets and design specs are allowed; they serve as implementation guidance until the story is implemented.
- The planning files are navigation and status aids, not documentation mirrors of the code.

---

## Codebase Navigation

When exploring an unfamiliar project, check for `docs/CODEMAPS/INDEX.md` first. If it exists, read it before using Glob/Grep — it provides a token-lean structural overview of the codebase (entry points, key modules, data flow). Generate codemaps with `/update-docs` after major features or refactoring.

---

## Behavioral Rules

- Do not expand scope without explicit request.
- Prefer clarity over cleverness.
- Make trade-offs explicit.
- Optimize for maintainability and evolvability.~
- Everytime a commit is done mark the task, story or epic as completed in PLAN.md
