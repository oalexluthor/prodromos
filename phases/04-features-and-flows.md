# Phase 4 — Features & Functional Flows

## Objective
Identify the application's features, what purpose they serve, where they enter the system, and how components/classes call one another during execution, linking them to the entities and business rules from Phase 3 and producing the modular deliverable directory `.code-map/deliverables/04-features-and-flows/` with `index.md` as the navigation router.

## Mandatory Inputs Before Starting
- Read `.code-map/deliverables/03-domain-and-rules/index.md` first and open only the specific child files needed from `.code-map/deliverables/03-domain-and-rules/`.
- Consult `.code-map/deliverables/02-architecture-and-modules.md` whenever needed to confirm modules, layers, or integrations/queues/jobs.
- When resuming mid-phase or after context compaction, read `.code-map/deliverables/04-features-and-flows/index.md` first and open only the target child file(s) needed for the active item.

## Phase 4 Specific Rules
- **Prioritize the diagnostic call chain:** Trace the sequence of classes, methods, functions, queries, events, or services that participate in the feature's logic and side effects. Avoid listing trivial calls with no diagnostic value (e.g., simple getters/setters, trivial string/date formatting, or routine logs).
- **Do not duplicate the Phase 3 catalog:** When a feature queries or mutates an entity or enforces a rule already recorded in `.code-map/deliverables/03-domain-and-rules/`, reference the entity/rule name and explain its role in that flow.
- **Honor module granularity:** Map **1 module per sub-tracker module item** (or cohesive sub-split child items `4.Xa`, `4.Xb` when a module is large), keeping reads focused on that module's context and its direct calls into other modules/services.
- **Modular file structure & ~500-line cap:** Persist each template area/module into its own file under `.code-map/deliverables/04-features-and-flows/` and keep every individual file under **~500 lines**. If a module or section file approaches ~500 lines, split it into numbered parts (`-part-1.md`, `-part-2.md`, ...) and register each file and its covered features/topics in `index.md`.
- **Mandatory evidence:** Every feature, route/trigger, and cross-class/method call must cite file path and symbol (`Class.method()` or `function()`), including line ranges or symbols when reading large files in chunks. If there is dynamic dispatch, an untraced asynchronous event, partial file inspection, or an ambiguous branch, mark it as `⚠️ Uncertain`.
- Honor the scope recorded in `master-tracker.md` (`full` or `partial: <slice>`).
- **Write-through per item:** Persist each completed item to the deliverable and mark `[x]` in the sub-tracker immediately before inspecting files for the next item.

---

## How the Phase 4 Sub-tracker Is Structured
- The `.code-map/trackers/04-features-and-flows.md` template contains:
  1. An initial item (**4.1**) to **gather entrypoints and build the initial feature inventory** by module;
  2. A dynamic section with **1 item per core module** identified in Phase 2 (e.g., `4.2 — Features and flows for module [Module Name]`), expandable into child tasks (`4.Xa`, `4.Xb`) if large;
  3. A final item (**4.F**) to **consolidate and review** `.code-map/deliverables/04-features-and-flows/`.
- If the copied sub-tracker still contains placeholder module items pending population from Phase 2, replace them with the real modules listed in `02-architecture-and-modules.md` before proceeding.

---

## Instructions by Sub-tracker Item Type

### Item 4.1 — Entrypoint gathering and initial feature inventory
1. Locate HTTP routes/endpoints, controllers/handlers, frontend routes/pages (if in scope), queue/event consumers/listeners, CLI commands, and scheduled jobs/cron tasks (using chunked reading for large route or config files).
2. Group these entrypoints by module and build the **initial feature inventory** (clear/provisional feature name, primary module, and entry trigger).
3. Create `.code-map/deliverables/04-features-and-flows/` if needed, write `01-entrypoints-and-inventory.md` (splitting into `-part-1.md`, `-part-2.md` if approaching ~500 lines), and initialize/update `index.md` with the link(s) to the inventory file(s).

### Module Items (e.g., 4.2, 4.3, ...) — Feature Details and Call Chain per Module
For each module (or dynamically split child item `4.Xa`, `4.Xb`) included in the current round:
1. **Purpose of each feature:** Define the functional purpose of the feature (problem solved, actor/trigger, and expected outcome).
2. **Trace calls across classes/components:** Open the module's entrypoint files (controller, handler, page, job, consumer) and follow the call chain down to services, use cases, repositories, external integrations, events, or persistence (using chunked reading for files above ~400–500 lines).
3. **Connect to domain and rules (Phase 3):** Indicate which entities, states/enums, and business rules from Phase 3 are read, validated, or mutated, as well as side effects (database writes, queues, events, external calls).
4. **Uncertainties and complexity:** Record critical branches, cross-module calls, or segments where the flow is unclear (`⚠️ Uncertain`).
5. **Persist module output:** Write/append the module's features and flows to `02-module-<module-slug>.md` (splitting into `-part-1.md`, `-part-2.md` if approaching ~500 lines) and update `index.md` immediately with the module title, features/subtopics covered, and exact file path.

### Final Phase Item (4.F) — Consolidate `04-features-and-flows/`
1. Review `index.md` and all files under `.code-map/deliverables/04-features-and-flows/` to verify that all features from the inventory (4.1) are detailed in module files, ~500-line file limits are respected, zero empty placeholders remain, and every claim is backed by evidence.
2. Write `03-cross-cutting-flows.md` (splitting into parts if needed) with the key interactions across modules, external services, and asynchronous flows.
3. Write `04-gaps-and-phase5-guide.md`, highlighting critical features, blind spots (`⚠️ Uncertain`), and core inputs for the final application map and sitemaps, and update `index.md` as the final navigation entry point for Phase 4.

---

## Deliverable Structure & Templates: `.code-map/deliverables/04-features-and-flows/`

### Router Template: `.code-map/deliverables/04-features-and-flows/index.md`
```markdown
# Phase 4 Index — Features & Functional Flows: [Project Name]

- **Scope:** `full` <!-- or `partial: <slice>` -->
- **Deliverable directory:** `.code-map/deliverables/04-features-and-flows/`

## Navigation Map (Topics, Subtopics & Modules)

| Topic / Subtopic / Module | File Path | Status / Notes |
| :--- | :--- | :--- |
| 1. Feature and Entrypoint Inventory (HTTP, non-HTTP, initial feature list) | `01-entrypoints-and-inventory.md` | `Done` / `⚠️ Uncertain` |
| 2. Module: `[Module Name]` (features, call chains, Phase 3 links, watchpoints) | `02-module-[slug].md` | `Done` / `Partial` |
| 3. Cross-Cutting Flows, Integrations & Dependencies | `03-cross-cutting-flows.md` | `In Progress` / `Consolidated` |
| 4. Gaps and Guide for Phase 5 (critical features & `⚠️ Uncertain`) | `04-gaps-and-phase5-guide.md` | `Pending` / `Done` |

```

### Section 1 Template: `01-entrypoints-and-inventory.md` (split into `-part-1.md`, `-part-2.md` if > ~500 lines)

```markdown
# Phase 4 — Feature and Entrypoint Inventory: [Project Name]

- **Scope:** `full` <!-- or `partial: <slice>` -->

## 1. Feature and Entrypoint Inventory

| Module | Feature | Entrypoint(s) (Route / Screen / Event / Job) | Source / Evidence |
| :--- | :--- | :--- | :--- |
| | | | |

```

### Section 2 Template (per Module / Part): `02-module-[slug].md` (or `-part-1.md`, `-part-2.md` if > ~500 lines)

```markdown
# Phase 4 — Features & Flows (`[Module Name]`): [Project Name]

- **Scope:** `full` <!-- or `partial: <slice>` -->

### Module: `[Module Name]`

#### Feature: `[Feature Name]`
- **Purpose:** [Functional goal and produced outcome]
- **Entrypoint:** `[trigger / route / method / event]` (`[file:line_or_symbol]`)
- **Call chain (main flow):**
  - `[ClassA.methodA()]` (`[file]`) -> calls `[ClassB.methodB()]` (`[file]`) -> [persists / queries / publishes event / calls external service]
- **Entities, rules, and side effects:**
  - *Entities and rules (ref. Phase 3):* [List involved entities/rules]
  - *Side effects / Output:* [Database write, state transition, queue, email, HTTP response, etc.]
- **Watchpoints / Uncertainties:** [Relevant branches, coupling, or `⚠️ Uncertain`]

```

### Section 3 Template: `03-cross-cutting-flows.md` (split into `-part-1.md`, `-part-2.md` if > ~500 lines)

```markdown
# Phase 4 — Cross-Cutting Flows, Integrations & Dependencies: [Project Name]

- **Scope:** `full` <!-- or `partial: <slice>` -->

## 3. Cross-Cutting Flows, Integrations, and Inter-Module Dependencies
- **Relevant inter-module interactions:** `[Module A]` -> `[Module B]` — [How they communicate and evidence]
- **Asynchronous flows / Jobs / External integrations:** [Summary of flows outside standard synchronous request handling]

```

### Section 4 Template: `04-gaps-and-phase5-guide.md`

```markdown
# Phase 4 — Gaps and Guide for Phase 5: [Project Name]

- **Scope:** `full` <!-- or `partial: <slice>` -->

## 4. Gaps and Guide for Phase 5
- **Summary of critical application features:** [Highlight core capabilities]
- **Uncertain points (`⚠️ Uncertain`) and remaining gaps:** [List]

```
