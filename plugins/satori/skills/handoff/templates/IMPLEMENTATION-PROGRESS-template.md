# Implementation Progress: {Task Name}

**Location**: `~/.claude/handoff/active/{task-id}-{slug}-PROGRESS.md`  
**Started**: {date}  
**Last Updated**: {date}  
**Status**: {In Progress / Blocked / Complete}

---

## Reach Check

{Required for any change that adds behaviour or coverage; write "Not applicable: {why}"
otherwise. Establish this BEFORE coding: who calls the code, and in which process or deployable
it runs. Mark each line VERIFIED (read in code or confirmed by running something), INFERRED
(reasoned, not confirmed) or UNKNOWN. A line still INFERRED or UNKNOWN after you investigate
becomes a question below, blocking if the coding depends on it.}

**Example**:
- Callers / entry points: `DeleteService.delete()` is called by the batch worker and by the
  public REST controller. VERIFIED (read both call sites)
- Runtime host: the batch worker wires the delete hook; the web app deployable does not.
  VERIFIED (read both configuration classes)
- Wired in the environment where the behaviour is observed: UNKNOWN until checked in dev

---

## Architectural Decisions Made During Implementation

### {Date}: {Decision Title}

**Decision**: {What was decided}

**Rationale**: {Why this decision was made - context, constraints, trade-offs}

**Impact**: {What changes in code/approach as a result}

**Files Affected**: {List of files created or modified}

---

## Progress Checklist

### Phase 1: {Phase Name}

- [ ] Task 1 - Brief description
- [ ] Task 2 - Brief description
- [ ] Task 3 - Brief description

### Phase 2: {Phase Name}

- [ ] Task 1 - Brief description

---

## Feedback for Orchestrating Session

### Blockers (reply needed before continuing)

{None | Each item is a hard stop — the implementing session is waiting. A question you cannot
proceed without is written under "Questions for the orchestrator" below and listed here by number.}

**Example**:
- **BLOCKED** on Q1: cannot implement `discoverRepos()` until it is answered.
- **BLOCKED**: the merge was denied by this session's permission settings; stopped, nothing else
  attempted.

---

### Questions for the orchestrator

{None | Anything that needs the orchestrator's judgment and that you could not settle by
investigating. One entry per question, numbered; the orchestrator answers under "Orchestrator
Replies" below. Do not ask what you can find out by reading code or running a command.}

**Example**:
- **Q1**: Should the `directory` discovery strategy in `fleet.json` follow symlinks or only real
  directories?
  - **Checked**: the handoff and `fleet.json` schema are silent; existing `repos/` entries are
    all real directories.
  - **Recommended answer**: real directories only, to avoid cycles.
  - **Blocked on**: `discoverRepos()` (Phase 2, task 1). Nothing else.

---

### Observations (no reply needed — FYI only)

{None | Corrections, surprises, lessons learned — work continues regardless}

**Example**:
- `-Djava-stack-logging.dryRun=true` is the correct flag; handoff doc had `-Dtransform.dryRun=true`
  (silently does nothing). Corrected in the production dry-run procedure above.
- `gh pr edit --body` silently fails on repos with Projects (classic); used REST API instead.

---

## Orchestrator Replies

{Written by the orchestrating session, not the implementer: answers to the questions above and
actions on other blockers, each citing the question number (or naming the blocker) and dated. The implementer re-reads this section whenever nudged and
before starting each phase.}

**Example**:
- **Re Q1** (2026-12-07): real directories only. Proceed.

---

## Deviations from Original Spec

{None | Deviations with rationale}

**Example**:
### Deviation: Changed JSON Schema Version Format

**Original Spec**: `"schema_version": "1.0"`  
**Implemented**: `"schema_version": "1.0.0"`

**Rationale**: Semantic versioning best practice includes patch number

**Impact**: Minor - documented in README, no breaking changes

---

## Notes & Observations

{Any other relevant information for orchestrating agent or future sessions}
