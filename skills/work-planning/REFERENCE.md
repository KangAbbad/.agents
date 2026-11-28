# Work Planning Reference

## Plan Structure

### Directory Layout

```
docs/
├── feature-plan/
│   └── {YYYYMMDD}/
│       └── {descriptive-topic}/
│           ├── README.md
│           ├── task-01.md
│           ├── task-02.md
│           └── ...
└── refactor-plan/
    └── {YYYYMMDD}/
        └── {descriptive-topic}/
            ├── README.md
            ├── task-01.md
            └── ...
```

### Directory Naming

**Format:** `{descriptive-topic}`

**Rules:**
- Must convey purpose at a glance
- Use specific action + target pattern
- Research codebase first — never guess

| Quality | Example | Why |
|---------|---------|-----|
| ✓ Good | `table-factory-migration` | Specific action + target |
| ✓ Good | `customer-crud-endpoint-refactor` | Clear scope |
| ✗ Bad | `refactor` | Too vague |
| ✗ Bad | `updates` | Meaningless |
| ✗ Bad | `fix-stuff` | No specificity |

---

## README Template

Every plan **must** include a `README.md`:

```markdown
# {Plan Title}

## Purpose

{What this plan achieves and why — 1-2 sentences}

## Scope

- {Area 1 of codebase affected}
- {Area 2 of codebase affected}
- {Any files, modules, or components}

## Execution Order

1. `task-01.md` — {brief description of what this task does}
2. `task-02.md` — {brief description} (depends on task-01)
3. `task-03.md` — {brief description} (independent)

## Notes

- {Any relevant context, risks, or decisions worth capturing}
- {Known issues or constraints}
- {Dependencies on other work}
```

### Required Sections

| Section | Purpose |
|---------|---------|
| **Purpose** | What and why (1-2 sentences) |
| **Scope** | Which areas of codebase are affected |
| **Execution Order** | Recommended task sequence with dependencies |
| **Notes** | Context, risks, decisions |

---

## Project Type Detection

Before creating task verification instructions, inspect project stack/files and classify the plan:

| Project Type | Signals | Task Verification Guidance |
|--------------|---------|----------------------------|
| frontend | React, Vue, Svelte, Remix, Next.js app UI, browser routes, UI components | E2E/browser tests for UI and API integration flows |
| backend | API routes, server handlers, database, workers, service-only code | API testing collections |
| full-stack | Both frontend UI and backend/API changes | Both frontend and backend guidance |
| unknown | Insufficient stack signals or unclear scope | Ask user or use generic project verification |

Only include verification guidance relevant to the detected project type. Do not list both frontend and backend instructions unless the plan is full-stack or unknown requires generic fallback. Unit tests are optional/additional only when the project uses them.

---

## Jev Model/Effort Routing

Run routing after task scope, dependencies, acceptance criteria, and likely file changes are known, but before the Completeness Audit. Load the `typesafe-ai` skill and ask Jev to choose a **valid `{weight, model, effort}` tuple for each task**. Emit one Choice candidate for each supported tuple; derive all three task fields directly from Jev's selection. Do not derive effort from a fixed task-to-effort lookup or choose it yourself.

Use this consistent weight rubric as judgment context:

| Weight | Typical task signals |
|--------|----------------------|
| `low` | Small, familiar, localized, reversible change; few decisions or dependencies |
| `medium` | Bounded multi-step work with ordinary uncertainty and verification |
| `high` | Broad or cross-file work, meaningful dependencies, novel decisions, or costly failure |
| `very-high` | Multiple interacting areas, substantial ambiguity, sensitive/security impact, or unusually demanding verification |

Jev may weigh signals in context; these examples are calibration guidance, not a rigid formula. Include the task's kind, scope, dependencies, ambiguity, change surface, impact of failure, and verification burden in the judgment state. Batch independent task questions when practical. Do not expose invalid model/effort combinations as candidates.

Routing constraints:

- Allowed models: GPT-6 Luna and GPT-6 Sol only. Exclude GPT-6 Astra and other high-level models.
- Implementation task: candidate model GPT-6 Luna, effort no higher than `max`.
- Discussion, planning, architecture, security, review, or debugging task: candidate model GPT-6 Sol, effort no higher than `high`.
- Other task kinds: let Jev choose Luna or Sol from supported pairs based on the task.
- Build candidates from the active Codex environment's actual model/effort support. Never assume every effort is valid for every model.
- Choice confidence is derived from the distribution over options; it is not a correctness guarantee. Do not invent a universal cutoff. If routing remains ambiguous, retain Jev's highest-probability allowed tuple, mark it provisional, and require confirmation before `COMPLETE`; do not substitute your own choice. Jev/API/credential failure means `pending Jev` and plan status `INCOMPLETE`, not a fabricated assignment.

Add these fields to every task:

```markdown
**Task Weight:** high
**Model/Effort:** GPT-6 Luna / High
**Jev Routing Confidence:** 0.84
```

Record Jev's returned confidence, not a value estimated by the planner. Keep the field visible in the task file. Do not put credentials or secrets in plan artifacts. Before execution, create the delegated agent with the recorded model and effort; if the current delegation tool cannot honor that pair, stop and report the mismatch.

---

## Task File Template

**Filename:** `task-01.md`, `task-02.md`, etc. (sequential numbering)

```markdown
**Workflow:**

- Load `AGENTS.md` for project-wide guidelines (architecture, patterns, constraints)
- Load `docs/code-standard/README.md` and only referenced docs needed for the current task
- Inspect project stack/files and confirm this plan is `{frontend|backend|full-stack|unknown}`
- Read existing business logic first
- Execute steps in order
- **If code changes made**: Run the project typecheck command to verify
- **If frontend plan**: Prioritize E2E/browser tests for UI and API integration flows
- **If backend plan**: Prioritize existing API testing collections for verification
- **If full-stack plan**: Prioritize both E2E/browser tests and API testing collections
- **If unknown plan**: Ask user or use the project's generic verification path
- **If project uses unit tests for affected code**: Run relevant unit tests as optional additional verification
- Use the declared `Model/Effort` pair when delegating this task; stop if the active delegation capability cannot honor it
- **If no violations found**: Skip typecheck/tests, mark as passed
- Set `**Passes:** true` after verification (or when no violations exist)

**Project Type:** {frontend|backend|full-stack|unknown}

**Refactoring Constraints:**

- Do NOT add/remove useEffect dependencies - keep as-is
- Do NOT rename/rephrase `type EntityType`

**Passes:** false

**Category:** {route|component|hook|service|type|utility}

**Description:** {Action-result, present tense, one line}

**Task Weight:** {low|medium|high|very-high}

**Model/Effort:** {GPT-6 Luna|GPT-6 Sol} / {Jev-selected, supported effort}

**Jev Routing Confidence:** {returned 0.00-1.00 value}

**Files Affected:**

- `{path/to/file-1}`
- `{path/to/file-2}`

**Steps:**

- {Imperative verb step 1}
- {Imperative verb step 2}
- {Imperative verb step 3}
```

### Task Fields Reference

| Field | Format | Required |
|-------|--------|----------|
| **Workflow** | Bullet list of execution instructions | ✓ Always |
| **Project Type** | `frontend`, `backend`, `full-stack`, or `unknown` | ✓ Always |
| **Refactoring Constraints** | Critical rules to preserve | Only for refactor plans |
| **Passes** | `false`, `true`, or `skipped - {reason}` | ✓ Always |
| **Category** | `route`, `component`, `hook`, `service`, `type`, `utility` | ✓ Always |
| **Description** | Action-result, present tense, one line | ✓ Always |
| **Task Weight** | `low`, `medium`, `high`, or `very-high`; determined with Jev | ✓ Always |
| **Model/Effort** | Jev-selected supported pair under the task-kind ceilings | ✓ Always |
| **Jev Routing Confidence** | Confidence returned with Jev's Choice answer | ✓ Always |
| **Files Affected** | List of specific file paths | ✓ Always |
| **Steps** | Imperative verbs, checklist format | ✓ Always |

### Category Definitions

| Category | Description | Example |
|----------|-------------|---------|
| **route** | Remix/React Router route files | `app/routes/dashboard.tsx` |
| **component** | React components | `app/components/Button.tsx` |
| **hook** | Custom React hooks | `app/hooks/useAuth.ts` |
| **service** | API service functions | `app/services/customer.ts` |
| **type** | TypeScript type definitions | `app/types/customer.ts` |
| **utility** | Helper/util functions | `app/utils/format.ts` |

---

## Required Workflow

### Before Starting

1. **Open task file** before coding
2. **Load `AGENTS.md`** for project-wide guidelines
3. **Load referenced docs** from `docs/code-standard/` as needed
4. **Read existing business logic** first

### During Execution

5. **Execute steps in order**
6. **Verify changes**:
   - Code changes made? → Run the project typecheck command
   - Frontend plan? → Prioritize E2E/browser tests for UI and API integration flows
   - Backend plan? → Prioritize existing API testing collections
   - Full-stack plan? → Prioritize both E2E/browser tests and API testing collections
   - Unknown plan? → Ask user or use generic project verification
   - Project uses unit tests for affected code? → Run relevant unit tests as optional additional verification
   - No violations found? → Skip verification, mark as passed

### After Completion

7. **Set `Passes: true`** after verification (or when no violations exist)

---

## Refactoring Constraints

**CRITICAL: When building refactoring plans ONLY, preserve:**

### 1. useEffect Dependencies

**Do NOT add or remove dependencies. Keep as-is.**

```typescript
// ❌ WRONG - Adding dependency
useEffect(() => {
  fetchData()
}, [fetchData, newDependency]) // Don't add newDependency

// ❌ WRONG - Removing dependency
useEffect(() => {
  fetchData()
}, []) // Don't remove existing dependencies

// ✅ CORRECT - Keep as-is
useEffect(() => {
  fetchData()
}, [fetchData])
```

### 2. EntityType Type

**Do NOT rename or rephrase this type name.**

```typescript
// ❌ WRONG - Renaming
type CustomerType = { ... }

// ❌ WRONG - Rephrasing
type EntityDataType = { ... }

// ✅ CORRECT - Keep exact name
type EntityType = { ... }
```

### 3. React Keys in .map() Loops

**When replacing `key={index}`:**

**ONLY use guaranteed unique identifiers:**
- `id`
- `value`
- `key`

**NEVER use potentially duplicable fields:**
- `name`
- `address`
- `label`
- `title`

```typescript
// ❌ WRONG - Using index
items.map((item, index) => <div key={index}>...</div>)

// ❌ WRONG - Using potentially duplicate field
items.map((item) => <div key={item.name}>...</div>)

// ✅ CORRECT - Using guaranteed unique identifier
items.map((item) => <div key={item.id}>...</div>)
```

---

## Passes Field Values

| Value | Meaning | When to Use |
|-------|---------|-------------|
| `false` | Pending verification | Initial state, task not started |
| `true` | Verified complete | After required verification passes |
| `skipped - {reason}` | Intentionally skipped | No code changes needed, or task deprecated |

### Examples

```markdown
**Passes:** false
```

```markdown
**Passes:** true
```

```markdown
**Passes:** skipped - no code changes required, only documentation updated
```

---

## Complete Example

### Plan Directory

```
docs/refactor-plan/20240115/customer-table-factory/
├── README.md
├── task-01.md
├── task-02.md
└── task-03.md
```

### README.md

```markdown
# Customer Table Factory Migration

## Purpose

Migrate customer list page from inline table to useTableFactory hook for consistency with other list pages.

## Scope

- Customer index route
- Customer query hooks
- Customer service layer

## Execution Order

1. `task-01.md` — Analyze current table implementation
2. `task-02.md` — Create column definitions using factory pattern (depends on task-01)
3. `task-03.md` — Replace table and verify types (depends on task-02)

## Notes

- Keep existing styling and behavior
- Ensure pagination still works
- Test with empty state
```

### task-01.md

```markdown
**Workflow:**

- Load `AGENTS.md` for project-wide guidelines
- Load `docs/code-standard/README.md`
- Inspect project stack/files and confirm this plan is `frontend`
- Read existing customer route implementation
- Execute steps in order
- **If code changes made**: Run `bun typecheck` to verify
- **If frontend plan**: Prioritize E2E/browser tests for UI and API integration flows
- Set `**Passes:** true` after verification

**Project Type:** frontend

**Refactoring Constraints:**

- Do NOT add/remove useEffect dependencies - keep as-is
- Do NOT rename/rephrase `type EntityType`
- When replacing key={index}, only use id/value/key, never name/address/label/title

**Passes:** false

**Category:** route

**Description:** Analyze current customer table implementation

**Files Affected:**

- `app/routes/_dashboard.customers._index/route.tsx`

**Steps:**

- Read current route component
- Identify table columns and their definitions
- Document current pagination logic
- Note any custom cell renderers
- List all useEffect dependencies currently used
```

---

## Planning Checklist

### Before Creating Plan

- [ ] Researched codebase for domain terms, stack, and patterns
- [ ] Classified plan as frontend, backend, full-stack, or unknown
- [ ] Chosen descriptive, specific topic name
- [ ] Determined if feature or refactor
- [ ] Identified all affected areas

### Plan Structure

- [ ] Directory follows naming convention: `{YYYYMMDD}/{descriptive-topic}`
- [ ] README.md has all required sections
- [ ] Execution order includes dependencies
- [ ] Each task is in separate file

### Task Files

- [ ] All task files have required fields
- [ ] Project Type is set and verification guidance matches it
- [ ] Category is valid
- [ ] Description uses action-result format
- [ ] Steps use imperative verbs
- [ ] Files Affected lists specific paths
- [ ] Every task has Jev-selected Task Weight, Model/Effort, and returned routing confidence
- [ ] Every model/effort pair is supported by the active environment and respects task-kind ceilings
- [ ] Missing/failed Jev routing is explicit; pending routing keeps the plan `INCOMPLETE`
- [ ] Passes starts as `false`
- [ ] Refactoring constraints included (if refactor plan)

### Completion

- [ ] All tasks executed in order
- [ ] Typecheck run for code changes
- [ ] Project-type verification run or documented
- [ ] Unit tests run only as optional/additional when project uses them
- [ ] All passes marked `true` or `skipped`
