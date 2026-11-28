---
name: work-planning
description: Create structured work plans with tasks for features or refactoring, including Jev-selected model and effort per task. Use when planning new features, organizing refactoring work, or breaking down complex changes into manageable tasks.
---

# Work Planning Skill

## Quick Start

Create a plan directory with README and task files:

```
docs/{feature-plan|refactor-plan}/{YYYYMMDD}/{descriptive-topic}/
├── README.md
├── task-01.md
├── task-02.md
└── ...
```

## Workflows

### Creating a Feature Plan

1. **Research codebase** to understand domain, stack, and patterns
2. **Classify project type** as frontend, backend, full-stack, or unknown
3. **Build the Decision Ledger** from the full discussion
4. **Create directory**: `docs/feature-plan/{YYYYMMDD}/{specific-topic}/`
5. **Write README.md** with Purpose, Scope, Execution Order, Notes, and Decision Ledger
6. **Create task files** (one per task): `task-01.md`, `task-02.md`, etc. with project-type verification only
7. **Assign Jev model/effort routing to every task** using the required routing workflow below
8. **Run the Completeness Audit**; do not implement until it reports `COMPLETE`
9. **Verify structure** matches examples in REFERENCE.md

### Creating a Refactor Plan

1. **Analyze code** to identify refactoring targets, stack, and project type
2. **Classify project type** as frontend, backend, full-stack, or unknown
3. **Build the Decision Ledger** from the full discussion
4. **Create directory**: `docs/refactor-plan/{YYYYMMDD}/{specific-topic}/`
5. **Write README.md** with refactoring scope, risks, and Decision Ledger
6. **Create task files** with **Refactoring Constraints** section and project-type verification only
7. **Mark dependencies** in Execution Order
8. **Assign Jev model/effort routing to every task** using the required routing workflow below
9. **Run the Completeness Audit**; do not implement until it reports `COMPLETE`

## Jev Model/Effort Routing (Required)

Every task must show its own weight and `Model/Effort`, selected by Jev after its scope, dependencies, affected files, and acceptance criteria are defined. Load the `typesafe-ai` skill and follow its current TypeSafe API guidance; do not substitute an unaided guess for a Jev result.

- Ask Jev a bounded Choice question for each task (batch independent task questions in one request when practical). Each candidate is a valid `{weight, model, effort}` tuple; derive the displayed fields from Jev's selected tuple, not a separate planner lookup.
- Use only GPT-6 Sol and GPT-6 Luna. GPT-6 Astra and other high-level models are excluded.
- Candidate model by task kind: implementation tasks use GPT-6 Luna; discussion, planning, architecture, security, review, and debugging tasks use GPT-6 Sol. Split materially different work into separate tasks when that improves routing. For other task kinds, let Jev choose between the permitted models based on the task description.
- Let Jev select effort according to task weight. Respect the established ceilings: GPT-6 Sol up to `high`; GPT-6 Luna up to `max`. Exclude unsupported model/effort combinations using the active environment's supported options; never assume effort labels are interchangeable between models.
- Include scope, dependencies, ambiguity, change surface, impact of failure, and verification burden in the judgment state. Apply one consistent weight rubric across the plan.
- Record the selected pair, task weight, and Jev confidence in each task file. Confidence describes answer-distribution concentration, not a guarantee of correctness; do not invent a universal confidence threshold.
- If the result is ambiguous, retain Jev's highest-probability allowed tuple, mark routing provisional, and obtain confirmation before `COMPLETE`; do not substitute your own choice. If Jev, TypeSafe credentials, or the service is unavailable, write `Model/Effort: pending Jev`, report the plan `INCOMPLETE`, and do not claim routing is complete or fabricate a result. Never print, copy, or persist API credentials; do not recommend a one-shell `export` as persistent setup.
- Before executing a task, use its declared pair when creating the delegated agent. If the active delegation capability cannot accept that model/effort, stop and report the mismatch instead of silently substituting another pair.

See [REFERENCE.md](REFERENCE.md#task-file-template) for the required task fields and template.

## Mandatory Decision Ledger

Before writing tasks, extract every decision from the complete discussion. Do not summarize away qualifiers, exceptions, rejected alternatives, or scope exclusions.

Record one row per atomic decision:

| ID | Status | Decision | Rejected alternatives / exclusions | Source | Exact destination | Task |
|----|--------|----------|------------------------------------|--------|-------------------|------|
| D-01 | confirmed / assumption / discovery | Exact rule and edge conditions | What is explicitly not included and why | Discussion or code evidence | `README.md#section` or `task-NN.md#section` | `task-NN.md` |

Rules:

- `confirmed`: explicitly agreed; preserve wording and nuance.
- `assumption`: required interpretation not confirmed; label it and obtain confirmation before `COMPLETE`.
- `discovery`: fact found in code/docs; cite exact path and line when known.
- Map every decision to an exact README/task section and assign at least one implementing or verifying task.
- Use exact known file paths. If unknown, add an explicit discovery step naming where and how to locate the path; never guess.
- Check explicitly for permissions matrix, lifecycle/state transitions, date boundaries and report basis, money/cash invariants, soft-delete/reversal behavior, uniqueness/concurrency, privacy, offline dependencies, reporting semantics, and UI language/copy. Record each as a decision, exclusion, assumption, or confirmed non-applicability.
- Compare ledger rows against each other. Resolve conflicting scope, terminology, behavior, ordering, and acceptance criteria before writing `COMPLETE`; do not silently choose one.

## Mandatory Completeness Audit

Run after README and all tasks are written. Audit from scratch in an independent pass, re-reading the original discussion rather than trusting the first extraction.

1. Create a decision matrix mapping every ledger ID to its exact README section, task, implementation step, verification step, and acceptance criterion.
2. Confirm every decision has a task assignment and testable acceptance criterion; no orphan decisions or ungrounded tasks.
3. Cross-check README, task files, execution order, dependencies, terminology, scope, exclusions, and acceptance criteria for contradictions.
4. Re-check all nuanced edge-case categories listed above and every rejected alternative.
5. Verify every task starts with `**Passes:** false`.
6. Verify every task has Jev-selected weight, model/effort, and confidence; confirm the pair is supported and within policy. Pending or provisional routing is not complete.
7. Report `INCOMPLETE` with missing/conflicting IDs and revise until no issue remains. Report `COMPLETE` only when every matrix cell is satisfied and contradictions are resolved.

**Gate:** No implementation may start until the independent audit reports `COMPLETE`. Plan creation is not complete before this gate.

## Directory Naming Rules

**Must be descriptive and specific:**

| Good | Bad |
|------|-----|
| `table-factory-migration` | `refactor` |
| `customer-crud-endpoint-refactor` | `updates` |
| `payment-method-api-cleanup` | `fix-stuff` |

## Task File Essentials

Every task must include:

- **Workflow**: Load AGENTS.md, inspect project type, read business logic, execute steps, verify
- **Project Type**: frontend, backend, full-stack, or unknown
- **Category**: route, component, hook, service, type, utility
- **Description**: Action-result, present tense
- **Files Affected**: Exact known paths, or explicit discovery steps when unknown
- **Decision IDs**: Every implemented or verified ledger decision assigned to the task
- **Task Weight**, **Model/Effort**, and **Jev Confidence**: Jev-generated routing metadata for this task
- **Acceptance Criteria**: Testable criteria for every assigned decision
- **Steps**: Imperative verbs, checklist format; include implementation and verification for each decision
- **Passes**: Always `false` in every newly created plan; implementation changes it only after verification

## Verification Checklist

Before creating task verification instructions:

- [ ] Inspect project stack/files
- [ ] Classify plan as frontend, backend, full-stack, or unknown
- [ ] Frontend? → Include E2E/browser tests for UI and API integration flows
- [ ] Backend? → Include API testing collections
- [ ] Full-stack? → Include both frontend and backend verification
- [ ] Unknown? → Ask user or use generic project verification
- [ ] Code changes made? → Run project typecheck
- [ ] Project uses unit tests for affected code? → Mention relevant unit tests as optional additional verification
- [ ] Avoid listing both frontend and backend guidance unless full-stack or unknown requires it
- [ ] Refactoring? → Preserve useEffect dependencies and EntityType
- [ ] Decision Ledger captures every confirmed decision, rejected alternative, exclusion, assumption, and discovery
- [ ] Every decision maps to an exact README/task section, task assignment, verification step, and acceptance criterion
- [ ] Every task has Jev-selected weight, model/effort, and confidence; the pair is supported and within model-specific ceilings
- [ ] Jev/API failures or unresolved routing are marked `pending Jev` and keep the plan `INCOMPLETE`
- [ ] Unknown paths have explicit discovery steps; no guessed paths
- [ ] All task `Passes` values are `false`
- [ ] Independent completeness audit reports `COMPLETE`; otherwise implementation is blocked

## Completion Rule

A plan is complete only when the Decision Ledger has no unresolved assumptions or contradictions, the decision matrix has no empty cells, cross-file checks pass, all task `Passes` values remain `false`, and an independent audit reports `COMPLETE`. Never infer completeness from document presence or a summary review.

## References

- [Plan Structure](REFERENCE.md#plan-structure)
- [README Template](REFERENCE.md#readme-template)
- [Task File Template](REFERENCE.md#task-file-template)
- [Refactoring Constraints](REFERENCE.md#refactoring-constraints)
