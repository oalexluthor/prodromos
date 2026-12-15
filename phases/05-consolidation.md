# Phase 5 — Consolidation, Semantic Sitemap & Final Application Map

## Objective
Unify, cross-reference, and synthesize findings from Phases 1 through 4 into a concise executive and technical reference document (`.code-map/deliverables/application-map.md`), assign traceable canonical IDs (`MOD-XX`, `ENT-XX`, `RULE-XX`, `FLOW-XX`, `SEC-XX`, `ARCH-XX`), generate auxiliary *sitemap* files for specialized downstream agents, and consolidate gaps and uncertainties (`⚠️ Uncertain`).

## Mandatory Inputs Before Starting
- Read `.code-map/deliverables/01-stack-and-structure.md`
- Read `.code-map/deliverables/02-architecture-and-modules.md`
- Read `.code-map/deliverables/03-domain-and-rules/index.md` (load child files under `03-domain-and-rules/` selectively per sub-item rather than loading the entire directory at once)
- Read `.code-map/deliverables/04-features-and-flows/index.md` (load child files under `04-features-and-flows/` selectively per sub-item rather than loading the entire directory at once)

## Phase 5 Specific Rules
- **Index-driven target selection per sub-item (anti-skip rule):** Never skip reading relevant deliverable files or synthesize solely from memory or index summaries. For **each sub-item** being executed, first explicitly list which prior deliverable files (including specific child files or `-part-N.md` segments) are relevant to that sub-item, look up their exact paths in the corresponding `index.md` (`03-domain-and-rules/index.md` and `04-features-and-flows/index.md`), and **read those target files** (using chunked reading if a child file is large) before writing/updating `application-map.md` or the sitemaps.
- **Progressive Disclosure during consolidation:** Navigate Phases 3 and 4 through their `index.md` routers. Read the selected child files for the active sub-item one module or topic at a time so the context window stays lean and avoids premature compaction.
- **Synthesize rather than copy-paste:** Do not dump entire raw tables from prior deliverables without curation. Consolidate what is essential for fast comprehension and explicitly cross-reference deliverables `01`–`02`, the `index.md` routers of `03-domain-and-rules/` and `04-features-and-flows/`, and the sitemaps when granular detail is needed.
- **Canonical and stable IDs:** Standardize identifiers (`MOD-01`, `ENT-01`, `RULE-01`, `FLOW-01`, `SEC-01`, `ARCH-01`) and reuse the exact same codes across `application-map.md`, `sitemap-security.md`, and `sitemap-domain-architecture.md` to enable cross-referencing by downstream agents. When resuming or running `DELTA_SYNC`, inspect the highest existing ID first and increment sequentially — never reuse or renumber persisted IDs.
- **Keep consolidated files lean (~500-line target):** Keep `application-map.md` and each sitemap focused and scannable. If a sitemap grows beyond ~500 lines in a very large repository, split it into numbered parts (`-part-1.md`, `-part-2.md`) and link them in Section 6 of `application-map.md`.
- **Avoid re-reading the entire repository:** Use deliverables `01`–`04` as the primary source. Only inspect a targeted source file (respecting the ~400–500-line chunked reading budget) if there is a direct contradiction between two deliverables or you need to confirm a critical detail before closing. Never open real secret files (e.g., `.env`); keep sensitive values as `[REDACTED]`.
- **Preserve traceability and uncertainties:** Every relevant claim must keep its evidence reference (file, class, route, or source deliverable path). Never hide ambiguous points — consolidate them explicitly in the risks and uncertainties section (`⚠️ Uncertain`).
- Honor the scope recorded in `master-tracker.md` (`full` or `partial: <slice>`).
- **Write-through per item:** Persist each completed item to the deliverable and mark `[x]` in the sub-tracker immediately before inspecting files for the next item.

---

## Instructions by Sub-tracker Item

### Item 5.1 — Executive overview, stack, and architectural landscape
For each sub-step below, explicitly list the target deliverable files needed, resolve their paths via the index when applicable, and read them before writing:
1. Synthesize the application's general purpose, functional scope, and observed topology (monolith, monorepo, backend + frontend, multi-service, etc.) from `01-stack-and-structure.md` and `02-architecture-and-modules.md`.
2. Consolidate the **Stack & Infrastructure** summary (primary languages, core frameworks, declared versions, package managers, database/persistence, and environment/containers) from `01-stack-and-structure.md`.
3. Consolidate the **Architecture & Modules** summary (predominant architectural style, hybrid patterns, observed architectural distortions, and summary table of core modules with `MOD-XX` IDs, associated folders/files, and boundaries) from `02-architecture-and-modules.md`.
4. Update sections **1. Executive Overview and Stack** and **2. Architecture and Modules** of `.code-map/deliverables/application-map.md`.

### Item 5.2 — Domain, business rules, features, and integrations
For each sub-step below, explicitly list the relevant child files (including any `-part-N.md` files), resolve their paths in `03-domain-and-rules/index.md` and `04-features-and-flows/index.md`, and read them incrementally before writing:
1. Check `.code-map/deliverables/03-domain-and-rules/index.md`, list the relevant files (`01-global-conventions.md`, `03-relationships-and-locations.md`, and the target `02-modules-*.md` files), and read them incrementally to consolidate global data conventions, core domain entities (`ENT-XX`), critical relationships, business rules (`RULE-XX`), and the diagnosis of **where business rules reside** (and where layer deviations occur).
2. Check `.code-map/deliverables/04-features-and-flows/index.md`, list the relevant files (`01-entrypoints-and-inventory.md`, `03-cross-cutting-flows.md`, and the target `02-module-*.md` files), and read them incrementally to build the consolidated catalog of **Features and Core Flows** (`FLOW-XX`) per module (purpose, entrypoint, summarized call chain, triggered entities/rules, and source files/functions).
3. Consolidate the map of **External Integrations, Queues, Jobs, and Cross-Cutting Flows** across modules using the read `03-cross-cutting-flows.md` and module files.
4. Update sections **3. Domain, Data, and Business Rules** and **4. Feature, Flow, and Integration Catalog** of `.code-map/deliverables/application-map.md`.

### Item 5.3 — Technical risks, gaps (`⚠️ Uncertain`), auxiliary sitemaps, and navigation guide
Before generating the risk synthesis and sitemaps, explicitly list the target gap/module/flow files needed for each sub-step, resolve their paths in `03-domain-and-rules/index.md` and `04-features-and-flows/index.md`, and read them:
1. Gather all uncertainties (`⚠️ Uncertain`), reading gaps, and blind spots accumulated across Phases 1–2, `03-domain-and-rules/04-gaps-and-phase4-guide.md`, and `04-features-and-flows/04-gaps-and-phase5-guide.md` (plus any targeted module files needed to verify open items), removing items already resolved in later phases.
2. List the main **architectural risks and technical debt** observed with evidence (`SEC-XX` / `ARCH-XX`), noting where they occur and their impact on security, maintenance, or documentation/ADRs.
3. Generate the two auxiliary *sitemap* files under `.code-map/sitemap/` (creating the directory if needed) from the consolidated findings and targeted child files when needed:
  - `.code-map/sitemap/sitemap-security.md`: entrypoints/routes (`FLOW-XX`), auth/authorization/secrets (`[REDACTED]`), persistence/external integrations, and watchpoints/uncertainties (`SEC-XX` / `⚠️ Uncertain`).
  - `.code-map/sitemap/sitemap-domain-architecture.md`: modules with associated folders/files (`MOD-XX`), entities and data sources (`ENT-XX`), business rules and where they reside (`RULE-XX`), plus deviations/changes and ADR candidates (`ARCH-XX`).
4. Create a **Quick Navigation Index** showing which deliverable (`01`–`02`), modular index (`03-domain-and-rules/index.md` / `04-features-and-flows/index.md`), main map, or sitemap (`sitemap-security.md` / `sitemap-domain-architecture.md`) to consult for each type of task (security audit, writing ADRs/documentation, onboarding, changing a business rule, building a feature, refactoring).
5. Update sections **5. Technical Risks, Debt, and Uncertainties (`⚠️ Uncertain`)** and **6. Quick Reference Guide to Deliverables and Sitemaps** of `.code-map/deliverables/application-map.md`.

### Item 5.F — Final review and closing of `application-map.md` and sitemaps
1. Review `.code-map/deliverables/application-map.md`, `.code-map/sitemap/sitemap-security.md`, and `.code-map/sitemap/sitemap-domain-architecture.md` (and cross-check against the referenced `index.md` files and child deliverables where needed) to verify consistency across IDs (`MOD-XX`, `ENT-XX`, `RULE-XX`, `FLOW-XX`, `SEC-XX`, `ARCH-XX`), module names, entities, features, and cited paths.
2. Ensure no unfilled generic placeholders remain, sensitive values use `[REDACTED]`, and all sections are complete.
3. Confirm Phase 5 completion in the sub-tracker, mark Phase 5 as `[x]` (`DONE`) in `.code-map/master-tracker.md`, and update `Last Synced Commit` with the current `git rev-parse HEAD` hash (if in a Git repository).

---

## Deliverable Template: `.code-map/deliverables/application-map.md`

```markdown
# Application Map — [Project Name]

> **Consolidated reverse-engineering and codebase mapping document.**
> Based on deliverables from Phases 1 to 4 under `.code-map/deliverables/` and complemented by semantic sitemaps under `.code-map/sitemap/`.

- **Scope:** `full` <!-- or `partial: <slice>` -->

---

## 1. Executive Overview and Stack
- **Application purpose:** [Clear summary of what the system does and who/what uses it]
- **Topology:** [Single repository / Monorepo / Backend + Frontend / Multi-service]
- **Core stack:**
  - *Languages:* [Primary and secondary]
  - *Frameworks & Runtimes:* [Main frameworks and declared versions]
  - *Database & Persistence:* [DBMS, ORM, migrations/DDL]
  - *Environment & Execution:* [Containers, main entrypoints, package/build managers]
- **Detailed reference:** `.code-map/deliverables/01-stack-and-structure.md`

## 2. Architecture and Modules
- **Predominant architectural style:** [Observed style]
- **Hybrid / secondary patterns:** [Observed combinations]
- **Relevant architectural distortions and deviations:**
  - `[ARCH-XX]` `[Distortion]` — [Impact, involved files/folders, and evidence]
- **Module map:**
| ID | Module | Core Responsibility | Key Folders / Files | Boundary / Coupling | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `MOD-01` | | | | | `Clear` / `Hybrid` / `⚠️ Uncertain` |
- **Detailed reference:** `.code-map/deliverables/02-architecture-and-modules.md` and `.code-map/sitemap/sitemap-domain-architecture.md`

## 3. Domain, Data, and Business Rules
- **Global data conventions:** [PK/FK, timestamps/soft delete, currency, enums/database objects]
- **Core entities and critical relationships:**
  - `[ENT-XX]` `[Entity]` (`[MOD-XX]`): [Role, origin, and key links]
- **Business rules and where they reside:**
  - `[RULE-XX]` `[Rule]` — [Where it resides, module/entity, and evidence]
  - *Layer/component distribution overview and deviations found:* [Summary]
- **Detailed reference:** `.code-map/deliverables/03-domain-and-rules/index.md` and `.code-map/sitemap/sitemap-domain-architecture.md`

## 4. Feature, Flow, and Integration Catalog
### Features by Module
| ID | Module (`MOD-XX`) | Feature | Purpose | Entrypoint | Main Flow (Summary Chain) | Source Files |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `FLOW-01` | | | | | | |

### Cross-Cutting Flows, Jobs, and External Integrations
- `[Flow / Job / Integration]` — [How it operates, involved modules/IDs, and evidence]
- **Detailed reference:** `.code-map/deliverables/04-features-and-flows/index.md` and `.code-map/sitemap/sitemap-security.md`

## 5. Technical Risks, Debt, and Uncertainties (`⚠️ Uncertain`)
- **Observed risks and technical debt:**
  - `[SEC-XX / ARCH-XX]` `[Risk / Debt]` — [Where it occurs, impact, and evidence]
- **Remaining uncertain points (`⚠️ Uncertain`):**
  - `[Uncertain item]` — [Why it remained open and where to verify in code]

## 6. Quick Reference Guide to Deliverables and Sitemaps
- **Auditing routes, auth, tokens, queries/procedures, secrets, or vulnerabilities/exposure?** Open `.code-map/sitemap/sitemap-security.md` first (and `.code-map/deliverables/04-features-and-flows/index.md` to locate specific module flow files when needed).
- **Writing ADRs, documenting domain/architecture, or checking changes in folders/modules/entities?** Open `.code-map/sitemap/sitemap-domain-architecture.md` first (and `02-architecture-and-modules.md` or `03-domain-and-rules/index.md` for deeper detail).
- **Setting up the environment, checking versions, scripts, or directory structure?** Consult `.code-map/deliverables/01-stack-and-structure.md`.
- **Understanding layers, module boundaries, tests, or architectural style?** Consult `.code-map/deliverables/02-architecture-and-modules.md`.
- **Locating tables, enums, relationships, or where a business rule lives?** Consult `.code-map/deliverables/03-domain-and-rules/index.md` and open only the target file.
- **Tracing an endpoint, screen, job, or call sequence across classes?** Consult `.code-map/deliverables/04-features-and-flows/index.md` and open only the target file.
