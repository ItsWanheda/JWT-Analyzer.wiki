The v2 development branch exposes a public Python namespace, `jwt_analyzer`. The API and its schema are still subject to change before the 2.0.0 release.

**Wiki navigation:** [Home](Home) · [Installation](Installation) · [Verification and Trust](Verification-and-Trust) · [Architecture](Architecture)

## Install

From the repository root in an activated virtual environment:

```bash
python -m pip install -e ".[dev]"
```

## Inspect a token without verifying it

```python
from jwt_analyzer import inspect_token

assessment = inspect_token(compact_jwt)
print(assessment.to_dict())
assert assessment.verification_status.value == "not_attempted"
```

`inspect_token()` parses the compact token and emits conservative token-only indicators. It does **not** verify a signature, issuer, audience, or remote verifier behavior. Its returned assessment does not retain the original compact token, but decoded claims can still contain sensitive data.

Malformed or over-limit token input can raise `ValueError`. Catch input errors at the boundary of your application and avoid exposing raw tokens in exception messages or telemetry.

## Verify with a public key

```python
from pathlib import Path
from jwt_analyzer import verify_with_public_key

assessment = verify_with_public_key(
    compact_jwt,
    Path("public.pem").read_text(encoding="utf-8"),
    algorithms=["RS256"],
    issuer="https://issuer.example",
    audience="example-api",
    leeway=0,
)

if assessment.verification_status.value != "verified":
    raise ValueError("JWT verification did not succeed")
```

`algorithms` is required and must be a non-empty list/sequence of supported asymmetric algorithm names. The key content must be a trusted PEM public key or public JWK. `issuer`, `audience`, and non-negative `leeway` are optional; omitted issuer/audience checks are not performed by this call.

A verified assessment confirms only the checks configured for this operation. Your application must still decide whether the token is authorized for the requested action.

## Result models

The public models are defined in `jwt_analyzer.models` and include:

- `Assessment` — a structured assessment with schema version, timestamp, header, claims, finding collection, verification status, warnings, and errors.
- `Finding` — a portable finding with a stable identifier, title, description, severity, confidence, category, recommendation, and evidence.
- `Severity` — `info`, `low`, `medium`, `high`, or `critical`.
- `Confidence` — `low`, `medium`, or `high` confidence in the observed indicator.
- `VerificationStatus` — `not_attempted`, `verified`, `invalid`, or `error`.

Serialize with `assessment.to_dict()` for JSON-friendly data:

```python
result = assessment.to_dict()
print(result["schema_version"])
print(result["verification_status"])
for finding in result["findings"]:
    print(finding["id"], finding["severity"], finding["title"])
```

Confidence describes confidence in the observation; it does not itself prove that a remote vulnerability is exploitable.

## Data handling

- Treat claims as untrusted until verification and application policy both pass.
- Treat the assessment as potentially sensitive because decoded claims are included.
- Redact personal data, secrets, and tokens before logging or exporting assessments.
- Do not expose assessment details to untrusted users or use findings as the only authorization control.

## API stability

The supported v2 import surface is `jwt_analyzer`. Internal modules such as `core.*` are not a public compatibility contract. Pin the version or commit you test, write contract tests around fields you consume, and review [Migration to v2](Migration-to-v2) before upgrading.

---

**Back:** [Verification and Trust](Verification-and-Trust) · **Next:** [HTTP API and Dashboard](HTTP-API-and-Dashboard)