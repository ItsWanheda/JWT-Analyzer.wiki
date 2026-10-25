JWT Analyzer v2 is being built around a clear boundary between inspection, verification, findings, integrations, and release evidence. Security and compatibility gates take priority over adding features quickly.

> **Release status:** `2.0.0.dev0` is unreleased development work. This page is a readable summary; the repository's roadmap document is the detailed source of truth.

**Wiki navigation:** [Home](Home) · [Architecture](Architecture) · [Testing and Quality](Testing-and-Quality) · [Migration to v2](Migration-to-v2)

## Milestones

| Milestone | Focus | Exit criteria, in plain language |
|---|---|---|
| **M0 — Security baseline** | Regression tests, JWT/JWKS hardening, packaging, CI, output redaction, documentation. | Clean build/install works; critical tests and security checks pass; known gaps are documented. |
| **M1 — Assessment engine** | Normalized `Assessment`/`Finding` schema; explicit parse, verify, and policy stages; deterministic output. | Contract tests lock down result shape and finding semantics. |
| **M2 — Verification and security intelligence** | Algorithm/key matrix, JWKS adversarial tests, bounded expensive work, fuzz/property tests. | Verification behavior and input/network limits are supported by negative tests. |
| **M3 — Stable Python API and CLI** | Public imports, documented commands, error/exit-code contracts, batch handling, config validation. | API/CLI contracts are tested across supported Python versions. |
| **M4 — Reporting and CI integrations** | Consistent JSON/HTML/SARIF behavior, schema validation, thresholds, redaction. | Reports agree on results; output escaping and SARIF validation pass. |
| **M5 — Optional HTTP service** | Versioned API, safe defaults, lifecycle, service abuse tests. | Authentication, Host, size/rate/time boundaries and non-persistence are tested. |
| **M6 — Dashboard and plugin ecosystem** | Dashboard workflow, explicit safe exports, versioned plugin contract, accessibility and E2E tests. | Plugin loading is opt-in; dashboard behavior has security and accessibility coverage. |
| **M7 — Release candidate** | Migration guide, cross-platform packaging, supply-chain evidence, independent security review. | No unresolved critical/high blockers; all documented release gates pass and maintainer approves. |

## Dependency order

```text
M0 → M1 → M2 → M3 → M4 → M7
                   └→ M5 → M6 → M7
```

The normalized schema and trusted verification boundary are prerequisites for higher-level interfaces. The optional service and dashboard must not weaken the security properties of the core tool.

## Current implemented slices are not milestone completion

The repository documents an initial optional HTTP service and same-origin dashboard, as well as a v2 API. These are partial implementations; independent review, broader adversarial tests, full contract coverage, and release checks remain separate requirements.

## Compatibility principles

- `jwt_analyzer` is the intended public v2 Python import surface.
- Decoding never implies verification.
- Token-only indicators must not be described as confirmed remote vulnerabilities.
- Secure defaults—explicit algorithm allowlists, TLS verification, bounded work, redaction, and safe network behavior—must not be removed for backwards compatibility.
- Do not tag or publish v2 until release gates pass and a maintainer explicitly approves it.

## Detailed plan

See [`docs/V2_ROADMAP.md`](https://github.com/ItsWanheda/jwt-analyzer/blob/main/docs/V2_ROADMAP.md) for issue IDs, milestone acceptance criteria, compatibility policy, and the full implementation checklist.

---

**Back:** [Security and Responsible Use](Security-and-Responsible-Use) · **Next:** [Migration to v2](Migration-to-v2)