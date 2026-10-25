JWT Analyzer is organized as a command-line tool with a public v2 Python API and optional service adapter. The design goal for v2 is to keep token inspection, cryptographic verification, findings, and presentation clearly separated.

**Wiki navigation:** [Home](Home) · [Python API](Python-API) · [Testing and Quality](Testing-and-Quality) · [Roadmap](Roadmap)

## High-level flow

```text
Input token / token file
        |
        v
 Parsing and structure checks
        |
        +--> token-only indicators / sensitive-data scan
        |
        +--> explicit verification path (trusted key + algorithm allowlist)
        |
        v
 Assessment / findings
        |
        +--> CLI output and reports
        +--> public Python API
        +--> optional HTTP API and dashboard
```

Inspection and verification are separate paths. A parse result must never be promoted to a verified status simply because decoding succeeded.

## Major areas

| Area | Responsibility |
|---|---|
| `main.py` | Click-based CLI entry point and legacy command workflows. |
| `jwt_analyzer/api.py` | Public v2 functions such as `inspect_token()` and `verify_with_public_key()`. |
| `jwt_analyzer/models.py` | Structured `Assessment` and `Finding` models plus normalized status/severity enums. |
| `jwt_analyzer/service.py` | Optional FastAPI/Uvicorn HTTP service and same-origin dashboard. |
| `core/parser.py` | Token parsing and claim extraction. |
| `core/security.py` | Security indicators such as algorithm policy and `kid` patterns. |
| `core/verification.py` | Public-key verification logic. |
| `core/jwks.py` | JWKS fetching and key selection for the CLI verification flow. |
| `core/sensitive_scanner.py` | PII/secret-like pattern checks. |
| `core/async_security.py` | Bounded/concurrent candidate-secret checks. |
| `core/diff.py` | Payload comparison. |
| `core/forgery.py` | Custom token creation used for authorized test scenarios. |
| `utils/report.py` | Report generation and redaction helpers. |
| `utils/io.py` | Input and text-file helpers. |

The exact source layout may evolve. The supported v2 public import surface is `jwt_analyzer`; internal modules are implementation details unless explicitly documented otherwise.

## Assessment contract

The `Assessment` model contains a schema version, assessment timestamp, verification status, signature-presence flag, decoded header/claims, findings, warnings, and errors. It does not retain or return the original compact token.

Each `Finding` carries a stable ID, title, description, severity, confidence, category, recommendation, and evidence. Confidence applies to the observation itself; it is not a substitute for proof of remote exploitability.

## Security boundaries

- **Untrusted data:** JWT headers and claims remain untrusted until verification and claim policy succeed.
- **Key trust:** keys and algorithm allowlists must come from trusted configuration.
- **Network trust:** JWKS retrieval must be constrained to expected trusted endpoints; user input must not become an arbitrary network destination.
- **Presentation:** reports and dashboards must render untrusted strings safely and redact sensitive data by default.
- **Service exposure:** the optional HTTP layer should bind to loopback by default, authenticate remote use, bound requests, and use TLS at the network boundary.
- **Plugins:** plugins execute code and require an explicit trust decision; do not auto-load arbitrary files.

## Extension points and ongoing work

The v2 roadmap calls for a stable finding/result schema, a documented public API and CLI contract, consistent reporters, additional service abuse testing, and an explicit versioned plugin model. See [Roadmap](Roadmap) for milestone acceptance criteria.

---

**Back:** [HTTP API and Dashboard](HTTP-API-and-Dashboard) · **Next:** [Testing and Quality](Testing-and-Quality)