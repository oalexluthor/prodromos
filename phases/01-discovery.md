# Phase 1 — Discovery & Stack

## Objective
Factually and traceably gather the directory structure, languages, frameworks, declared versions, package managers, entrypoints, and environment/infrastructure configurations of the legacy application, producing the deliverable `.code-map/deliverables/01-stack-and-structure.md`.

## Phase 1 Specific Rules
- **Do not** infer business rules or detail internal layers in this phase; record only what is directly observable and note questions/hypotheses for Phase 2.
- **Do not** deeply read long documentation files (manuals, specs, wikis, PDFs) in this phase; treat any existing documentation strictly as **declared intent** to be contrasted against actual code in Phase 2.
- **Always** ignore dependency, build, cache, VCS, and analysis artifact directories:
  `node_modules`, `.git`, `.code-map`, `.reversa`, `_reversa_sdd`, `vendor`, `dist`, `build`, `out`, `target`, `bin`, `obj`, `coverage`, `__pycache__`, `.venv`, `venv`, `.cache`, `.next`, `.nuxt`.
- **Always** cite the exact file or path where each version, package, or entrypoint was observed.
- If mapping under a `partial` scope recorded in `master-tracker.md`, focus inspection on the target slice while noting root-level stack/infrastructure files needed for context.
- **Write-through per item:** Persist each completed item to the deliverable and mark `[x]` in the sub-tracker immediately before inspecting files for the next item.

---

## Instructions by Sub-tracker Item

### Item 1.1 — Directory tree and initial topology
1. List the application directory structure honoring the exclusion list.
2. Identify whether there are subprojects, services, or top-level modules (e.g., `backend/`, `frontend/`, `api/`, `worker/`, `mobile/`, `shared/`).
3. Note any documentation directories or key root docs found (e.g., `docs/`, `adr/`, `README.md`, `CONTRIBUTING.md`) by path/name only, without reading full contents yet.
4. Record the observed topology (e.g., single repository, monorepo, separated backend and frontend) and update section **1. Topology and Directory Structure** of `.code-map/deliverables/01-stack-and-structure.md`.

### Item 1.2 — File count by extension and languages
1. Count files by relevant extension (excluding ignored directories and generated/lock files irrelevant to source languages, or noting them separately if needed).
2. Group by language and identify primary vs. secondary languages (e.g., C#, TypeScript, PHP, Java, Python, Go, SQL, HTML/CSS).
3. Update section **2. Languages (Count by Extension)** of `.code-map/deliverables/01-stack-and-structure.md`.

### Item 1.3 — Manifests, frameworks, libraries, versions, and package managers
1. Locate and read dependency and build manifests present in the project, including:
  - `package.json` (and lockfiles such as `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock` when relevant to confirm the package manager)
  - `requirements.txt`, `pyproject.toml`, `Pipfile`, `poetry.lock`
  - `pom.xml`, `build.gradle`, `build.gradle.kts`, `settings.gradle*`
  - `*.csproj`, `*.sln`, `Directory.Build.props`, `global.json`
  - `go.mod`
  - `composer.json`
  - `Gemfile`, `Cargo.toml`, `pubspec.yaml`
2. Extract frameworks, core libraries, declared versions, and package managers/runtimes. If a version comes from an external property/variable/SDK and is not fixed in the snippet read, mark it as `⚠️ Uncertain` and note where to resolve it.
3. Update section **3. Frameworks, Libraries, and Versions** of `.code-map/deliverables/01-stack-and-structure.md`.

### Item 1.4 — Entrypoints, scripts, and environment/infrastructure
1. Identify startup/entrypoint files (e.g., `Program.cs`, `Startup.cs`, `main.py`, `app.py`, `manage.py`, `index.ts`, `main.ts`, `server.js`, `artisan`, `Application.java`, `main.go`).
2. Read execution, build, test, and lint scripts (e.g., `scripts` sections in `package.json`, `Makefile`, `Taskfile.yml`, basic CI/CD pipelines if present).
3. Inspect environment and container files (`Dockerfile`, `docker-compose*.yml`, `.env.example`, `appsettings*.json`) without exposing real secrets (if a `.env` file contains sensitive values, record only key names or redact values with `[REDACTED]`).
4. Update section **4. Entrypoints, Scripts, and Environment** of `.code-map/deliverables/01-stack-and-structure.md`.

### Item 1.5 — Consolidate deliverable `01-stack-and-structure.md`
1. Review all sections of `.code-map/deliverables/01-stack-and-structure.md` to ensure consistency, zero unfilled placeholders, and file-path traceability.
2. Fill in section **5. Gaps, Uncertainties, and Hypotheses for Phase 2** with items that require verification during architectural inspection.
3. Confirm that the file is saved and ready for Phase 1 closure.

---

## Deliverable Template: `.code-map/deliverables/01-stack-and-structure.md`

# Phase 1 — Discovery & Stack: [Project Name]

- **Scope:** `full` <!-- or `partial: <slice>` -->

## 1. Topology and Directory Structure
- **Observed topology:** [Single repository / Monorepo / Backend + Frontend / Multi-service / ⚠️ Uncertain]
- **Subprojects / Key folders:** [List key directories and their apparent role]
- **Documentation folders / files (unread in Phase 1):** [List paths such as `docs/`, `adr/`, `README.md`, or `None observed`]
- **Summary tree:**

```text
[Filtered directory tree]
```

* **Evidence:** [Verified paths]

## 2. Languages (Count by Extension)

| Extension | Language | File Count | Scope / Notes | Evidence |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

* **Primary language(s):** [Fill in]
* **Secondary languages / scripts / templates:** [Fill in]

## 3. Frameworks, Libraries, and Versions

| Layer / Scope | Package / Framework / Runtime | Declared Version | Manager | Manifest / Source | Status |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  | `Confirmed` / `⚠️ Uncertain` |

## 4. Entrypoints, Scripts, and Environment

* **Identified entrypoints:**
* `[path/file]` — [Observed initial purpose]


* **Key commands / scripts:**
* `[command or script]` — [Source, e.g., `package.json`, `Makefile`]


* **Environment and infrastructure:**
* [Containers, external services declared in compose, config/env files]



## 5. Gaps, Uncertainties, and Hypotheses for Phase 2

* [List unresolved versions, hidden dependencies, monolith/microservice/coupling suspicions, and areas requiring code inspection in Phase 2]

