# Domain and Architecture Sitemap — <project-name>

> **Purpose:** Navigation index of modules, folders/files, entities, business rules, core flows, coupling/dependencies, module health, and architectural deviations for technical documentation, ADRs, and safe code changes.
> **Source:** `.code-map/deliverables/01-stack-and-structure.md`, `02-architecture-and-modules.md`, `03-domain-and-rules/index.md`, `04-features-flows/index.md`, and `application-map.md`.
> **ID Rule:** Reuse the exact canonical IDs (`MOD-XX`, `ENT-XX`, `RULE-XX`, `FLOW-XX`, `ARCH-XX`, and `SEC-XX` when referenced) established in `application-map.md`. Do not renumber or invent conflicting IDs.

- **Scope:** `full` <!-- or `partial: <slice>` -->

## Visual Style Guide (Mandatory Conventions)
Use these visual markers consistently across this document:
- **Health / Operational Status:**
  - `🟢 Healthy` — Core paths work as expected with clear boundaries and no blocking defects.
  - `🟡 Degraded / Partial` — Core paths work, but there are orphans, dead code, missing UI links, or minor/partial gaps.
  - `🟠 High Risk / Coupled` — Heavy coupling, shared mutable state, fragile contracts, or risky/broken secondary paths.
  - `🔴 Broken / Critical` — Core runtime failure, broken flow, or critical production/data risk.
- **Uncertainty & Evidence:**
  - `⚠️ Uncertain` — Ambiguity, unverified assumption, doc/code drift, or partial inspection.
  - Always cite exact paths (`file:line`), symbols, or canonical IDs (`MOD-XX`, `ENT-XX`, `RULE-XX`, `FLOW-XX`, `ARCH-XX`).

---

## 1. Modules and File Map (`MOD-XX`)
- **Predominant & secondary architectural styles:** [Concise summary + link to `application-map.md` §2]

| ID | Module / Area | Responsibility | Key Folders / Files | Coupling / Notes | Health Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `MOD-01` | | | | | |

---

## 2. Entities and Data Sources (`ENT-XX`)
- **Global persistence conventions (summary):** [PK/FK, timestamps/soft delete/active flags, monetary representation, enums/DB objects — detail in `03-domain-and-rules/index.md`]

| ID | Entity / Table / View / Procedure | Module (`MOD-XX`) | Origin (Model / Migration / External / `⚠️ Uncertain`) | Key Fields / Enums / Constraints | Key Relationships & Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ENT-01` | | | | | |

---

## 3. Business Rules Index (`RULE-XX`)
| ID | Rule / Invariant / Transition | Module (`MOD-XX`) | Where Implemented (Layer / Class / Method / File) | Evidence / `⚠️ Uncertain` |
| :--- | :--- | :--- | :--- | :--- |
| `RULE-01` | | | | |

---

## 4. Core Flows and Integrations Index (`FLOW-XX`)
| ID | Flow / Feature | Module (`MOD-XX`) | Entrypoint | Key Classes / Side Effects | Evidence / `⚠️ Uncertain` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `FLOW-01` | | | | | |

---

## 5. Coupling, Dependencies, and Async / External Map
- **Shared entities & central hubs:** [Which entities/models/tables are shared across multiple modules and why changes there have blast radius]
- **Cross-module gates & dependencies:** [Middlewares, events, listeners, shared services, or contracts coupling `MOD-XX` to other modules]
- **Async flows, queues, schedulers & external integrations:** [Concise flow/summary of queues, workers/schedulers, events, and third-party APIs — detail in `04-features-flows/index.md`]

---

## 6. Module Health Summary
| Module (`MOD-XX`) | Health Status | Key Defects, Orphans, or Risks (IDs / Evidence) | What Requires Care Before Changing |
| :--- | :--- | :--- | :--- |
| `MOD-01` | | | |

---

## 7. Architectural Deviations, Changes, and ADR Candidates (`ARCH-XX`)
- **`[ARCH-01]` <Short title of observed deviation, pattern, or drift>:** <what exists today vs. expected separation, doc/code drift, or prior state>.
  - *Impacted IDs & paths:* `MOD-XX` / `ENT-XX` / `RULE-XX` / `FLOW-XX` — `<path/file_or_folder>`
  - *ADR / change impact:* <why it matters for refactoring, ADRs, or maintenance; flag `⚠️ Uncertain` if intent is unclear>
