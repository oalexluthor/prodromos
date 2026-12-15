# Phase 2 — Architecture & Modules

## Objective
Identify the real architectural topology of the application (predominant style, hybrid patterns, and distortions relative to the declared design), delimit the core system modules, survey the entry/data/test surface, and produce the deliverable `.code-map/deliverables/02-architecture-and-modules.md`.

## Mandatory Inputs Before Starting
- Read `.code-map/deliverables/01-stack-and-structure.md` (Phase 1 deliverable).
- Consult `references/architectures-overview.md` to standardize the classification of architectural styles and distortions.

## Phase 2 Specific Rules
- **Do not** map every table column, domain entity, or business rule line by line in this phase — that belongs to **Phase 3**. Focus here on **structure, module boundaries, layers, and macro flows**.
- **Separate** declared/structural architecture (e.g., folder names and conventions) from the actual architecture observed in code flows, recording hybrid patterns and distortions.
- **Always** cite file paths, directories, routes/controllers, models/migrations, or tests as evidence. Mark anything requiring deeper inspection in Phases 3 or 4 as `⚠️ Uncertain`.
- Honor the scope recorded in `master-tracker.md` (`full` or `partial: <slice>`), explicitly noting cross-module dependencies outside the target slice when observed.
- **Write-through per item:** Persist each completed item to the deliverable and mark `[x]` in the sub-tracker immediately before inspecting files for the next item.

---

## Instructions by Sub-tracker Item

### Item 2.1 — Macro topology, layers, and architectural style
1. Based on `01-stack-and-structure.md` and `references/architectures-overview.md`, inspect the layer/folder organization (e.g., controllers/routes, services/use cases, repositories/models/entities, DTOs/requests/responses, workers/jobs/events).
2. Classify the **predominant** architectural style and any **hybrid/secondary patterns** (e.g., Modular Monolith + Layered/MVC + partial CQRS + queues).
3. Record **observed distortions** (e.g., *Fat Controllers*, *pass-through services*, direct coupling to ORM/HTTP, mismatch between folder naming and actual responsibility) and the **macro request/execution flow**.
4. Update section **1. Topology and Architectural Style** of `.code-map/deliverables/02-architecture-and-modules.md`.

### Item 2.2 — Core module delimitation and boundaries
1. Identify the **core modules** of the application by inspecting:
   - Domain/feature folders (`src/<domain>/`, `app/<domain>/`, `internal/<domain>/`, namespaces/packages);
   - Groupings of routes, controllers, handlers, commands, events, or screens/menus;
   - Coupling and boundaries between modules (direct dependencies, events/messaging, shared utilities).
2. For each identified module, record: name, folder(s)/path(s), apparent macro responsibility, main dependencies, and clarity/isolation level (`⚠️ Uncertain` if boundaries are blurred).
3. Update section **2. Core Modules and Boundaries** of `.code-map/deliverables/02-architecture-and-modules.md`.

### Item 2.3 — Data surface, external integrations, and tests
1. Conduct a **high-level survey** of the data layer: list directories/files for migrations, DDL/schemas, ORM models/entities, stored procedures/views/triggers (if visible), and how modules access or share the database.
2. Identify external integrations, queues/brokers, scheduled jobs, third-party APIs, or webhooks referenced in structure/configuration/infrastructure layers.
3. Survey the test surface: identified test frameworks and approximate count/location of test files (e.g., `*.test.*`, `*.spec.*`, `*Test.java`, `*Tests.cs`, `test_*.py`), noting what can already be inferred about structural coverage.
4. Update section **3. Data, Integrations, and Test Surface** of `.code-map/deliverables/02-architecture-and-modules.md`.

### Item 2.4 — Consolidate deliverable `02-architecture-and-modules.md` and prepare Phase 3
1. Review `.code-map/deliverables/02-architecture-and-modules.md` to verify consistency with Phase 1, zero empty placeholders, and evidence across all sections.
2. Fill in section **4. Gaps and Guide for Phase 3**, listing the modules/areas that should drive entity and business rule decomposition in Phase 3.
3. Confirm that the file is saved and ready for Phase 2 closure.

---

## Deliverable Template: `.code-map/deliverables/02-architecture-and-modules.md`


# Phase 2 — Architecture & Modules: [Project Name]

- **Scope:** `full` <!-- or `partial: <slice>` -->

## 1. Topology and Architectural Style
- **Predominant style:** [e.g., Modular Monolith / Layered / MVC / Clean / Hexagonal / CQRS / ⚠️ Uncertain]
- **Secondary patterns / Hybridism:** [List observed combinations or `None evident`]
- **Declared vs. actual architecture:** [Comparative summary between folder/naming structure and observed runtime behavior]
- **Observed architectural distortions and anti-patterns:**
  - `[Distortion]` — [Where it occurs and evidence]
- **Macro execution / request flow:**
```text
[Layer/Component A] -> [Layer/Component B] -> [Layer/Component C]

```

* **Evidence:** [Verified paths]

## 2. Core Modules and Boundaries

| Module | Path(s) / Scope | Macro Responsibility | Coupling / Boundary | Status |
| --- | --- | --- | --- | --- |
|  |  |  |  | `Clear` / `Hybrid` / `⚠️ Uncertain` |

* **Notes on module boundaries and inter-module dependencies:** [Fill in]

## 3. Data, Integrations, and Test Surface

* **Data layer (high-level survey):**
* *Migrations / DDL / Schema:* `[paths]`
* *ORM / Models / Entities (overview):* `[paths]`
* *Data sharing / Database:* [Single database, multiple databases, schemas, coupling risks]


* **External integrations, queues, and jobs:**
* `[Integration / Queue / Job]` — [Purpose and evidence]


* **Test surface:**
* *Frameworks:* [List]
* *Test files found:* [Approximate count and directories/patterns]
* *Observation:* [Count limitations and critical areas lacking evident tests]



## 4. Gaps and Guide for Phase 3

* **Priority modules for domain and business rule analysis:** [List in suggested order]
* **Open points (`⚠️ Uncertain`) to investigate in Phase 3:** [List]
