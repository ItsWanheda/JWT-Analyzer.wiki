> **Status:** optional, unreleased v2 development functionality. Do not expose it directly to the public internet or treat it as an authentication/authorization service.

**Wiki navigation:** [Home](Home) · [Installation](Installation) · [Python API](Python-API) · [Security and Responsible Use](Security-and-Responsible-Use)

## Install and start locally

```bash
python -m pip install -e ".[service]"
```

Optionally require bearer authentication for assessment routes:

**macOS / Linux**

```bash
export JWT_ANALYZER_API_TOKEN="$(python -c 'import secrets; print(secrets.token_urlsafe(32))')"
jwt-analyzer-api --host 127.0.0.1 --port 8765
```

**Windows PowerShell**

```powershell
$env:JWT_ANALYZER_API_TOKEN = (py -c "import secrets; print(secrets.token_urlsafe(32))")
jwt-analyzer-api --host 127.0.0.1 --port 8765
```

Open `http://127.0.0.1:8765/dashboard` in your browser. The service is optional; the CLI and Python package do not require the service extra.

## Routes

### `GET /api/v1/health`

Returns a small public health response with status/version information. It is not a readiness guarantee for every external dependency or application-level requirement.

### `POST /api/v1/inspect`

Request:

```json
{"token":"<compact JWT>"}
```

Returns a normalized assessment with `verification_status: "not_attempted"`. It parses and inspects the token but does not verify a signature or assert that a target is vulnerable.

### `POST /api/v1/verify`

Request:

```json
{
  "token": "<compact JWT>",
  "public_key": "<trusted PEM public key or public JWK>",
  "algorithms": ["RS256"],
  "issuer": "https://issuer.example",
  "audience": "example-api",
  "leeway": 0
}
```

The `algorithms` list is required and must be non-empty. The documented service accepts supported asymmetric algorithms for public-key verification. The `public_key` field is key material, not a URL; the service does not provide an arbitrary JWKS URL fetch endpoint.

## Remote binding — read before changing the host

Non-loopback binds require explicit opt-in, a bearer token at least 32 characters long, and exact Host allowlist entries. Example:

```bash
export JWT_ANALYZER_API_TOKEN="$(python -c 'import secrets; print(secrets.token_urlsafe(32))')"
jwt-analyzer-api \
  --host 0.0.0.0 \
  --port 8765 \
  --allow-remote \
  --allowed-host analyzer.internal.example
```

This service speaks HTTP. Use remote mode only behind a TLS-terminating reverse proxy or on a private, access-controlled network. Never send bearer tokens over an untrusted network in clear text, and never use wildcard Host entries.

## Current protections documented by the project

- Loopback-first default binding.
- Optional bearer-token authentication for assessment routes.
- Host-header allowlist checks.
- Request-body and compact-token size limits.
- Per-client rate limits on assessment POST routes.
- Security headers and restrictive Content Security Policy.
- Same-origin dashboard/API; no CORS middleware is enabled.
- Request bodies and results are not persisted or logged by the service module.
- Dashboard JWT/API-token values are not written to local/session storage; results remain in page memory and are rendered as text.

These controls reduce risk but do not make an experimental service automatically production-ready. Responses may still contain sensitive decoded claims.

## Error responses

| HTTP status | Documented meaning |
|---|---|
| `400` | Invalid JSON or non-object request body. |
| `401` | Required or invalid bearer token. |
| `413` | Request body or compact token exceeded its size limit. |
| `422` | Invalid fields, malformed token structure, or invalid verification constraints. |
| `429` | Per-client request rate limit exceeded. |

A cryptographically invalid token is represented as an assessment with `verification_status: "invalid"`; it is not necessarily an HTTP transport error.

## Known limitations

The project documentation identifies additional work before production use, including independent security review, slow-client/concurrency testing, complete OpenAPI/schema tooling, TLS/proxy deployment guidance, and broader end-to-end/accessibility tests. Keep it loopback-only for local experiments unless you understand and enforce the full network boundary.

For the maintained detailed reference, see [`docs/HTTP_SERVICE.md`](https://github.com/ItsWanheda/jwt-analyzer/blob/main/docs/HTTP_SERVICE.md).

---

**Back:** [Python API](Python-API) · **Next:** [Architecture](Architecture)