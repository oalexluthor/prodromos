<p align="center">
  <img src="assets/logo.png" alt="Prodromos Logo" width="240" />
</p>

# Prodromos

> **Reverse engineering & legacy codebase mapping skill** — incremental, evidence-based, and built for local/low-VRAM agent workflows.

**Prodromos** (*πρόδρομος*, Greek for *"forerunner"* or *"scout"*) is an Agent Skill designed to map unfamiliar and legacy codebases step by step. Instead of dumping an entire repository into context or producing speculative summaries, it conducts a controlled reconnaissance across **5 progressive phases**, backing every finding with concrete file/symbol references and human-in-the-loop checkpoints.

**Current version:** `1.5.0`

---

## Why Prodromos?

- **Round-Based Execution:** Work in rounds — a single checklist item, a chosen batch (e.g. `3.1–3.3`), or a full phase — always at your chosen pace, with a mandatory pause at the end of each round.
- **Atomic Write-Through per Item:** Every checkbox (including dynamically split child items like `3.8a`, `3.8b`) is an atomic disk transaction: analyze → persist the deliverable → mark `[x]` in the sub-tracker → only then move on. Deliverables survive context compaction with zero lost work.
- **Lazy-Loaded Instructions:** Loads only the active phase manual and sub-tracker, keeping context lean and predictable—ideal for local models and constrained VRAM environments.
- **Modular Deliverables with a ~500-Line Cap:** Multi-module phases (Phases 3 and 4) emit a directory with a lightweight `index.md` router plus focused child files (`-part-1.md`, `-part-2.md` when needed) instead of monolithic reports.
- **Chunked Reading Budget:** Files above ~400–500 lines are never loaded whole — inspection is outline-first, then targeted line ranges, with `file:line` evidence and `⚠️ Uncertain` flags for uninspected stretches.
- **Evidence-Based Documentation:** Every architectural claim, module boundary, business rule, or call chain must cite real file paths, classes, routes, or symbols. Ambiguities are explicitly flagged as `⚠️ Uncertain`.
- **Two-Level State Tracking:** Separates macro phase progress and sync metadata (`master-tracker.md`) from granular per-phase micro-tasks (`trackers/01-*.md` – `05-*.md`).
- **Scope Control & Commit Tracking:** Record `full` or `partial: <slice>` scope, a `Baseline Commit`, and a `Last Synced Commit` — then use **Delta Sync** to re-map only what changed since the last sync.
- **Strict Read-Only & Redaction Guardrails:** Never modifies source code outside `.code-map/` and automatically redacts credentials, tokens, and PII (`*******` / `[REDACTED]`).

---

## The 5-Phase Mapping Pipeline

| Phase | Manual | Sub-Tracker | Deliverable | Focus |
| :--- | :--- | :--- | :--- | :--- |
| **1. Reconnaissance** | `phases/01-discovery.md` | `01-stack-and-structure.md` | `01-stack-and-structure.md` | Stack, runtimes, dependencies, directory layout, entrypoints & scripts |
| **2. Architecture** | `phases/02-architecture.md` | `02-architecture.md` | `02-architecture-and-modules.md` | Architectural styles, hybrid patterns/distortions, modules, data & test surface |
| **3. Domain & Rules** | `phases/03-domain-and-rules.md` | `03-domain-and-rules.md` | `03-domain-and-rules/` (`index.md` + child files) | Data conventions, entities, relationships, and where business rules live |
| **4. Features & Flows** | `phases/04-features-and-flows.md` | `04-features-and-flows.md` | `04-features-and-flows/` (`index.md` + child files) | User/system features, entry triggers, call chains, and cross-module side effects |
| **5. Consolidation** | `phases/05-consolidation.md` | `05-consolidation.md` | `application-map.md` + `.code-map/sitemap/` | Unified executive & technical map, canonical IDs, semantic sitemaps, technical debt/risks |

---

## Repository Structure

```text
prodromos/
├── SKILL.md                          # Master orchestrator, guardrails & execution loop
├── phases/
│   ├── 01-discovery.md               # Phase 1 instructions & deliverable template
│   ├── 02-architecture.md            # Phase 2 instructions & deliverable template
│   ├── 03-domain-and-rules.md        # Phase 3 instructions & deliverable templates (modular)
│   ├── 04-features-and-flows.md      # Phase 4 instructions & deliverable templates (modular)
│   └── 05-consolidation.md           # Phase 5 instructions & deliverable/sitemap templates
├── references/
│   └── architectures-overview.md     # Reference guide for architectural styles & legacy distortions
└── templates/
    ├── master-tracker.md             # Master phase-level checklist + scope/sync metadata
    ├── sitemap-security.md           # Security sitemap template (auth, secrets, SEC-XX risks)
    ├── sitemap-domain-architecture.md# Domain & architecture sitemap template (MOD/ENT/RULE-XX)
    └── trackers/
        ├── 01-stack-and-structure.md # Phase 1 granular checklist
        ├── 02-architecture.md        # Phase 2 granular checklist
        ├── 03-domain-and-rules.md    # Phase 3 granular checklist (per-module, dynamic children)
        ├── 04-features-and-flows.md  # Phase 4 granular checklist (per-module, dynamic children)
        └── 05-consolidation.md       # Phase 5 granular checklist
```

### Generated Workspace in the Target Project (`.code-map/`)

When invoked inside a target repository, Prodromos bootstraps an isolated `.code-map/` directory without touching existing source files:

```text
<target-repo>/
└── .code-map/
    ├── master-tracker.md             # Phase status, scope, Baseline/Last Synced Commit, Checkpoint & Delta Sync logs
    ├── trackers/                     # Active granular checklists per phase
    ├── deliverables/                 # Progressive Markdown reports
    │   ├── 01-stack-and-structure.md
    │   ├── 02-architecture-and-modules.md
    │   ├── 03-domain-and-rules/      # index.md + child files (one per module/section)
    │   ├── 04-features-and-flows/    # index.md + child files (one per module/section)
    │   └── application-map.md        # Final consolidated map (Phase 5)
    └── sitemap/
        ├── sitemap-security.md           # Attack surface, auth, secrets, SEC-XX risks
        └── sitemap-domain-architecture.md # Modules, entities, rules, flows, ARCH-XX deviations
```

### Canonical IDs

Phase 5 assigns stable, cross-referenced IDs reused across `application-map.md` and both sitemaps: `MOD-XX` (modules), `ENT-XX` (entities), `RULE-XX` (business rules), `FLOW-XX` (features/flows), `SEC-XX` (security risks), `ARCH-XX` (architectural deviations/ADR candidates).

---

## 🚀 Installation & Usage

### 1. Install the Skill

Clone this repository into your agent's skills directory (compatible with **Claude Code**, **Codex**, **Cursor**, **Pi**, and other Agent Skills-compatible tools):

```bash
git clone https://github.com/oalexluthor/prodromos.git ~/.claude/skills/prodromos
```

*(Adjust the destination path according to your agent runtime's skills folder.)*

### 2. Run It

1. Open your target legacy repository in your coding agent.
2. Invoke the skill manually:

```text
/prodromos
```

3. On the **first run**, Prodromos initializes `.code-map/`, copies the tracker templates, records the repository's current commit as `Baseline Commit`, and asks whether you want to map the **full repository** or a **specific slice** (module, folder, or flow). Then it executes the first round of tasks.
4. **Review the checkpoint output**, inspect the updated deliverables in `.code-map/deliverables/`, and run `/prodromos` again to advance. Each round can run **one item**, a **batch** (e.g. `3.1–3.3`), or a **full phase** — your call.
5. At the end of each phase, Prodromos presents a **Phase Checkpoint** and waits for your confirmation before starting the next phase.
6. Once mapping is complete, run `/prodromos` with a sync request (e.g. "sync") whenever new commits land: Prodromos diffs `Last Synced Commit..HEAD`, reopens only the impacted phases/items, and updates `Last Synced Commit` when done.

---

## Guardrails & Operating Rules

1. **Round-Based Execution:** One item by default, or a batch/full phase when explicitly requested; no pausing inside a round, but a mandatory stop at the end of it.
2. **Atomic Write-Through per Item:** Persist each completed item (including dynamic child items `X.Ya`, `X.Yb`) to the deliverable and mark it `[x]` in the sub-tracker before inspecting the next item — never batch writes at the end.
3. **Read-Only Source Code:** Never edits, renames, or deletes files outside `.code-map/`.
4. **Sensitive Data Protection:** Credentials, API keys, tokens, and PII found in configs, fixtures, or comments are never written to deliverables (`*******` / `[REDACTED]`).
5. **Evidence or Silence:** Every claim cites file paths (and line ranges/symbols for large files). Anything ambiguous is flagged as `⚠️ Uncertain`, never guessed.
6. **Size Discipline:** Individual deliverable files stay under ~500 lines (auto-split into `-part-N.md`), and source files over ~400–500 lines are read in targeted chunks only.
7. **Explicit Scope:** The mapping scope (`full` or `partial: <slice>`) is recorded in `master-tracker.md` and honored in every phase.

---

## 📄 License

This project is licensed under the [Apache License 2.0](LICENSE.md) — see the [NOTICE](NOTICE.md) file for attribution details.
