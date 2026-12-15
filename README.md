
<p align="center">
  <img src="assets/logo.png" alt="Prodromos Logo" width="240" />
</p>

# Prodromos

> **Reverse engineering & legacy codebase mapping skill** — incremental, evidence-based, and built for local/low-VRAM agent workflows.

**Prodromos** (*πρόδρομος*, Greek for *"forerunner"* or *"scout"*) is an Agent Skill designed to map unfamiliar and legacy codebases step by step. Instead of dumping an entire repository into context or producing speculative summaries, it conducts a controlled reconnaissance across **5 progressive phases**, backing every finding with concrete file/symbol references and human-in-the-loop checkpoints.

---

## Why Prodromos?

- **Atomic Step-by-Step Execution:** Processes **one checklist item per invocation**, pausing for manual review before advancing.
- **Lazy-Loaded Instructions:** Loads only the active phase manual and sub-tracker, keeping context lean and predictable—ideal for local models and constrained VRAM environments.
- **Evidence-Based Documentation:** Every architectural claim, module boundary, business rule, or call chain must cite real file paths, classes, routes, or symbols. Ambiguities are explicitly flagged as `⚠️ Uncertain`.
- **Two-Level State Tracking:** Separates macro phase progress (`tracker-mestre.md`) from granular per-phase micro-tasks (`trackers/01-*.md` – `05-*.md`).
- **Strict Read-Only & Redaction Guardrails:** Never modifies source code outside `.code-map/` and automatically redacts credentials, tokens, and PII (`*******` / `[REDACTED]`).

---

## The 5-Phase Mapping Pipeline

| Phase | Manual | Sub-Tracker | Deliverable | Focus |
| :--- | :--- | :--- | :--- | :--- |
| **1. Reconnaissance** | `phases/01-discovery.md` | `01-discovery.md` | `01-stack-and-structure.md` | Stack, runtimes, dependencies, directory layout, entrypoints & scripts |
| **2. Architecture** | `phases/02-architecture.md` | `02-architecture.md` | `02-architecture-and-modules.md` | Architectural styles, hybrid patterns/distortions, modules, data & test surface |
| **3. Domain & Rules** | `phases/03-domain-and-rules.md` | `03-domain-and-rules.md` | `03-domain-and-rules.md` | Data conventions, entities, relationships, and where business rules live |
| **4. Features & Flows** | `phases/04-features-and-flows.md` | `04-features-and-flows.md` | `04-features-and-flows.md` | User/system features, entry triggers, call chains, and cross-module side effects |
| **5. Consolidation** | `phases/05-consolidation.md` | `05-consolidation.md` | `application-map.md` | Unified executive & technical map, technical debt/risks, and navigation index |

---

## Repository Structure

```text
prodromos/
├── SKILL.md                          # Master orchestrator, guardrails & execution loop
├── phases/
│   ├── 01-discovery.md          # Phase 1 instructions & deliverable template
│   ├── 02-architecture.md             # Phase 2 instructions & deliverable template
│   ├── 03-domain-and-rules.md          # Phase 3 instructions & deliverable template
│   ├── 04-features-and-flows.md         # Phase 4 instructions & deliverable template
│   └── 05-consolidation.md            # Phase 5 instructions & deliverable template
├── references/
│   └── arquiteturas-resumo.md        # Reference guide for architectural styles & distortions
└── templates/
    ├── tracker-mestre.md             # Master phase-level checklist template
    └── trackers/
        ├── 01-discovery.md      # Phase 1 granular checklist
        ├── 02-architecture.md         # Phase 2 granular checklist
        ├── 03-domain-and-rules.md      # Phase 3 granular checklist (per-module)
        ├── 04-features-and-flows.md     # Phase 4 granular checklist (per-module)
        └── 05-consolidation.md        # Phase 5 granular checklist

```

### Generated Workspace in the Target Project (`.code-map/`)

When invoked inside a target repository, Prodromos bootstraps an isolated `.code-map/` directory without touching existing source files:

```text
<target-repo>/
└── .code-map/
    ├── tracker-mestre.md             # Overall phase status (PENDING / IN_PROGRESS / DONE)
    ├── trackers/                     # Active granular checklists per phase
    └── deliverables/                 # Progressive Markdown reports + final mapa-da-aplicacao.md

```

---

## 🚀 Installation & Usage

### 1. Install the Skill

Clone this repository into your agent's skills directory (compatible with **Claude Code**, **Codex**, **Cursor**, **Pi**, and other Agent Skills-compatible tools):

```bash
git clone [https://github.com/oalexluthor/prodromos.git](https://github.com/oalexluthor/prodromos.git) ~/.claude/skills/prodromos

```

*(Adjust the destination path according to your agent runtime's skills folder.)*

### 2. Run Step by Step

1. Open your target legacy repository in your coding agent.
2. Invoke the skill manually:
```text
/prodromos

```


3. On the **first run**, Prodromos initializes `.code-map/`, copies the tracker templates, and executes item `1.1`.
4. **Review the checkpoint output**, inspect the updated deliverable in `.code-map/deliverables/`, and run `/prodromos` again to advance one micro-task at a time until `mapa-da-aplicacao.md` is complete.

---

## Guardrails & Operating Rules

1. **One Micro-Task per Turn:** Executes strictly one `[ ]` checkbox per invocation and stops for manual verification.
2. **Read-Only Source Code:** Never edits, renames, or deletes files outside `.code-map/`.
3. **Sensitive Data Protection:** Credentials, API keys, tokens, and PII found in configs, fixtures, or comments are never written to deliverables (`*******` / `[REDACTED]`).
4. **Explicit Uncertainty (`⚠️ Incerto`):** Dynamic dispatch, implicit events, or unclear legacy behavior are flagged rather than guessed.

---

## 📄 License

This project is licensed under the [Apache License 2.0](LICENSE.md) — see the [NOTICE](NOTICE.md) file for attribution details.
