# Security Sitemap — <project-name>

> **Purpose:** Navigation index of attack surface, route/middleware gates, authentication/authorization, secrets (`[REDACTED]`), persistence/integrations, auditability, and security risks (`SEC-XX`) for security audits and hardening.
> **Source:** `.code-map/deliverables/01-stack-and-structure.md`, `02-architecture-and-modules.md`, `03-domain-and-rules/index.md`, `04-features-flows/index.md`, and `application-map.md`.
> **ID & Secret Rule:** Reuse the exact canonical IDs (`SEC-XX`, `FLOW-XX`, `MOD-XX`, `RULE-XX`, `ARCH-XX`) established in `application-map.md`. Never expose real secrets, tokens, credentials, or PII — always use `[REDACTED]`.

- **Scope:** `full` <!-- or `partial: <slice>` -->

## Visual Style Guide (Mandatory Conventions)
Use these visual markers consistently across this document:
- **Severity / Risk Level:**
  - `🔴 Critical / High` — Direct auth/access bypass, IDOR, secret/PII exposure, unauthenticated/broken critical flow, or high-impact failure.
  - `🟠 Medium / Hardening` — Missing rate limit, weak/incomplete guard, stale/conflicting auth path, or partial security gap.
  - `🟡 Low / Hygiene` — Minor config/scaffolding drift, missing non-critical check, or low-impact observation.
- **Verification & Uncertainty:**
  - `✅ Verified` — Confirmed in code/config/route inspection.
  - `⚠️ Uncertain` — Ambiguity, unverified assumption, doc/code drift, or partial inspection.
  - Always cite exact paths (`file:line`), symbols, or canonical IDs (`SEC-XX`, `FLOW-XX`, `MOD-XX`, `RULE-XX`, `ARCH-XX`).

---

## 1. Middleware × Routes Matrix and Rate Limiting
- **Effective route/middleware groups:**

| Middleware Stack | Grouped Routes / Entrypoints (`FLOW-XX`) | Effective Gate & Notes (`✅ Verified` / `⚠️ Uncertain`) |
| :--- | :--- | :--- |
| | | |

- **Rate limiting summary:** [Where throttling/rate limiters are enforced vs. where sensitive/business routes lack limits — cite `file:line` and `SEC-XX`]

---

## 2. Authentication, Authorization, and Secrets (`[REDACTED]`)
- **Authentication & session flows:** [Login, registration, OAuth, password reset, 2FA, email verification, logout — note active vs. inactive/orphan paths and `FLOW-XX`]
- **Authorization & ownership checks:** [Guards, middlewares, policies, inline ownership checks, or missing checks — cite `file:line` and `⚠️ Uncertain`]
- **Secrets, tokens, and sensitive config:**

| Secret / Sensitive Item | Where Referenced / Stored | Handling & Exposure Notes (`[REDACTED]`) |
| :--- | :--- | :--- |
| | | `[REDACTED]` |

---

## 3. Persistence, Integrations, and Audit Trail
| Target (DB / Queue / External API / Storage) | Direction & Auth/Transport | Data / Side Effects & Audit Coverage | Source & `⚠️ Uncertain` |
| :--- | :--- | :--- | :--- |
| | | | |

- **Audit trail & privacy/compliance notes:** [How mutations/security-relevant actions are logged or missed, plus data minimization / PII / retention watchpoints]

---

## 4. Security Risks and Watchpoints Index (`SEC-XX`)
| ID | Severity | Risk / Watchpoint Summary | Target (`file:line` / `FLOW-XX` / `MOD-XX`) | Impact & `⚠️ Uncertain` |
| :--- | :--- | :--- | :--- | :--- |
| `SEC-01` | | | | |

---

## 5. Hardening Priorities (Consolidated Order)
1. [Highest-priority fix with `SEC-XX` / `ARCH-XX` IDs and target files/flows]
2. [Next priority fix...]
