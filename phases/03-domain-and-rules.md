# Phase 3 — Domain, Entities & Business Rules

## Objective
Map global data conventions, identify entities/tables, enums, and relationships, and locate where business rules reside (and what they do) for each core module, producing the modular deliverable directory `.code-map/deliverables/03-domain-and-rules/` with `index.md` as the navigation router.

## Mandatory Inputs Before Starting
- Read `.code-map/deliverables/02-architecture-and-modules.md` (Phase 2 deliverable), especially the core modules and the Phase 3 guide/gaps.
- Consult `.code-map/deliverables/01-stack-and-structure.md` only when confirming stack details, ORM setup, or persistence paths.
- When resuming mid-phase or after context compaction, read `.code-map/deliverables/03-domain-and-rules/index.md` first and open only the target child file(s) needed for the active item.

## Phase 3 Specific Rules
- **Do not** blindly read every class in the project or produce a "line-by-line diary" of trivial DTOs, getters/setters, or empty wrappers. Perform **role-based triage** within the module and deeply inspect what defines **entities/data structures** and **business rules**.
- **Do not** describe full end-to-end UI or endpoint flows in this phase — that belongs to **Phase 4** (*Features & Functional Flows*). Focus here on **entities, relationships, states/enums, and the location/content of business rules**.
- **Always** cite file paths, classes, functions, queries/migrations, or tables (and line ranges or symbols when reading large files in chunks) as evidence. If there is ambiguity, partial file inspection, or lack of clarity, mark it as `⚠️ Uncertain`.
- **Modular file structure & ~500-line cap:** Persist each template area into its own file under `.code-map/deliverables/03-domain-and-rules/` and keep every individual file under **~500 lines**. If a module or section file approaches ~500 lines, split it into numbered parts (`-part-1.md`, `-part-2.md`, ...) and register each file and its topics/subtopics in `index.md`.
- Honor the scope recorded in `master-tracker.md` (`full` or `partial: <slice>`).
- **Write-through per item:** Persist each completed item to the deliverable and mark `[x]` in the sub-tracker immediately before inspecting files for the next item.

---

## How the Phase 3 Sub-tracker Is Structured
- The `.code-map/trackers/03-domain-and-rules.md` template contains:
  1. An initial item (**3.1**) for **global data and persistence conventions**;
  2. A dynamic section with **1 item per core module** identified in Phase 2 (e.g., `3.2 — Module: [Module Name]`), expandable into child tasks (`3.Xa`, `3.Xb`) if large;
  3. A final item (**3.F**) to **consolidate and review** `.code-map/deliverables/03-domain-and-rules/`.
- If the copied sub-tracker still contains placeholder module items pending population from Phase 2, replace them with the real modules listed in `02-architecture-and-modules.md` before proceeding.

---

## Instructions by Sub-tracker Item Type

### Item 3.1 — Global data and persistence conventions
1. Inspect migrations, DDL/schemas, ORM configurations, or model/entity conventions to identify recurring database/persistence patterns:
  - Primary key conventions (UUID, BigInt/serial, composite keys, etc.) and foreign keys;
  - Timestamp conventions (`created_at`, `updated_at`, soft delete, audit trails);
  - Monetary value representation (integer cents, decimal/numeric, float, etc.);
  - Enum, status, or check constraint conventions and where relevant database objects reside (views, stored procedures, triggers, functions).
2. Create `.code-map/deliverables/03-domain-and-rules/` if needed, write `.code-map/deliverables/03-domain-and-rules/01-global-conventions.md`, and initialize/update `.code-map/deliverables/03-domain-and-rules/index.md` with the link to `01-global-conventions.md`.

### Module Items (e.g., 3.2, 3.3, ...) — Entity and Business Rule Analysis per Module
For each module (or dynamically split child item `3.Xa`, `3.Xb`) included in the current round:
1. **Lightweight file triage:** List relevant files in the module grouped by role:
  - *Data / Persistence:* entities, models, schemas, migrations, repositories/queries.
  - *Rules / Logic:* services, use cases, domain services, handlers, validators, policies, state machines/enums.
  - *Low priority / Noise:* simple DTOs, direct mappers, or files without domain logic (note only what is relevant).
  - If a module exceeds ~6 non-trivial files or splits into sub-areas (`3.Xa`, `3.Xb`), group data/persistence and rules/logic cleanly across child items.
2. **Entities, enums, and relationships:** Identify the module's entities/models/tables, what each represents in the domain, critical fields/enums, and relationships (1:1, 1:N, N:N, including cross-module entity links).
3. **Where business rules reside and what they do:** Read logic files, validations, state transitions, and critical queries in the module (using chunked reading for files above ~400–500 lines) to map:
  - *Where* each rule lives (class/file/function/query/trigger);
  - *What* the rule does (validations, calculations, state transitions, domain permissions, side effects);
  - *Where* rules appear outside expected layers (e.g., inside controllers, raw queries, or database triggers), flagging `⚠️ Uncertain` when intent is unclear.
4. **Persist module and cross-cutting updates:** Write/append the module block to `.code-map/deliverables/03-domain-and-rules/02-modules-<module-slug>.md` (splitting into `-part-1.md`, `-part-2.md` if approaching ~500 lines), append cross-module relationships/notes to `03-relationships-and-locations.md` (respecting the ~500-line cap), and update `index.md` with every topic, subtopic, module, and file path.

### Final Phase Item (3.F) — Consolidate `03-domain-and-rules/`
1. Review `index.md` and all files under `.code-map/deliverables/03-domain-and-rules/` to verify cross-module consistency, ~500-line file limits, zero unfilled placeholders, and evidence for every claim.
2. Consolidate in `03-relationships-and-locations.md` (splitting into parts if needed) the overall picture of where business rules live across the system and recurring architectural deviations.
3. Write `04-gaps-and-phase4-guide.md`, highlighting critical entities/rules and uncertain points (`⚠️ Uncertain`) to examine when mapping features and flows, and update `index.md` as the final navigation entry point for Phase 3.

---

## Deliverable Structure & Templates: `.code-map/deliverables/03-domain-and-rules/`

### Router Template: `.code-map/deliverables/03-domain-and-rules/index.md`
```markdown
# Phase 3 Index — Domain, Entities & Business Rules: [Project Name]

- **Scope:** `full` <!-- or `partial: <slice>` -->
- **Deliverable directory:** `.code-map/deliverables/03-domain-and-rules/`

## Navigation Map (Topics, Subtopics & Modules)

| Topic / Subtopic / Module | File Path | Status / Notes |
| :--- | :--- | :--- |
| 1. Global Data Conventions (PK/FK, timestamps, money, enums/DB objects) | `01-global-conventions.md` | `Done` / `⚠️ Uncertain` |
| 2. Module: `[Module Name]` (entities, enums, business rules, deviations) | `02-modules-[slug].md` | `Done` / `Partial` |
| 3. Relationships and Rule Locations (cross-module links & rule distribution) | `03-relationships-and-locations.md` | `In Progress` / `Consolidated` |
| 4. Gaps and Guide for Phase 4 (critical items & `⚠️ Uncertain`) | `04-gaps-and-phase4-guide.md` | `Pending` / `Done` |

```

### Section 1 Template: `01-global-conventions.md`

```markdown
# Phase 3 — Global Data Conventions: [Project Name]

- **Scope:** `full` <!-- or `partial: <slice>` -->

## 1. Global Data Conventions
- **Primary Keys (PK) and Foreign Keys (FK):** [Observed pattern and evidence]
- **Timestamps, Auditing, and Soft Delete:** [Observed pattern and evidence]
- **Monetary Values:** [Observed pattern and evidence, e.g., cents, decimal, or `⚠️ Uncertain`]
- **Enums, States, and Database Objects (Views/SPs/Triggers):** [Observed pattern and evidence]

```

### Section 2 Template (per Module / Part): `02-modules-[slug].md` (or `-part-1.md`, `-part-2.md` if > ~500 lines)

```markdown
# Phase 3 — Module Domain & Rules (`[Module Name]`): [Project Name]

- **Scope:** `full` <!-- or `partial: <slice>` -->

### Module: `[Module Name]`
- **Inspected files (by role):**
  - *Data/Persistence:* `[paths]`
  - *Rules/Logic:* `[paths]`
  - *Ignored / Low priority:* `[summary or paths]`
- **Entities and Enums:**
  - `[Entity / Table]` (`[file/source]`): [Domain role, key fields/enums, and main relationships]
- **Business Rules (Location and Behavior):**
  - `[Rule / Invariant / Calculation / Transition]` — *Location:* `[file/class/method/query]` — *Behavior:* [Objective description] — *Status:* `Confirmed` / `⚠️ Uncertain`
- **Module Deviations and Notes:** [Rules outside expected layers, couplings, or uncertain points]

```

### Section 3 Template: `03-relationships-and-locations.md` (split into `-part-1.md`, `-part-2.md` if > ~500 lines)

```markdown
# Phase 3 — Relationships and Rule Locations: [Project Name]

- **Scope:** `full` <!-- or `partial: <slice>` -->

## 3. Relationships and Rule Locations
- **Relevant relationships across entities/modules:**
  - `[Entity A]` -> `[Entity B]` ([1:1 / 1:N / N:N / ⚠️ Uncertain]): [Context and evidence]
- **Where business rules reside in the system:** [Summary of distribution across layers/files and recurring deviations]

```

### Section 4 Template: `04-gaps-and-phase4-guide.md`

```markdown
# Phase 3 — Gaps and Guide for Phase 4: [Project Name]

- **Scope:** `full` <!-- or `partial: <slice>` -->

## 4. Gaps and Guide for Phase 4
- **Critical items to cross-reference with routes, screens, events, and jobs in Phase 4:** [List]
- **Uncertain items (`⚠️ Uncertain`) pending clarification:** [List]

```
