> **Core rule:** parsing, signature verification, claim validation, and authorization are separate stages.

**Wiki navigation:** [Home](Home) · [JWT Fundamentals](JWT-Fundamentals) · [Python API](Python-API) · [Security Checks](Security-Checks)

## The four stages

1. **Parse:** split and decode the compact token structure. Parsed values are still attacker-controlled.
2. **Verify:** validate the cryptographic signature using a trusted key and explicit accepted algorithm(s).
3. **Validate claims:** enforce issuer, audience, time, and other required-claim rules.
4. **Authorize:** apply the application's own role, scope, tenant, account-state, and resource-access rules.

A successful earlier stage does not automatically complete the later stages.

## v2 Python API states

The v2 public API exposes `VerificationStatus` values:

| Status | Meaning |
|---|---|
| `not_attempted` | Inspection occurred without a verification attempt. |
| `verified` | The configured cryptographic and claim checks succeeded. |
| `invalid` | Verification was completed but the token/signature/claims did not pass. |
| `error` | Verification could not be completed reliably. Inspect errors and configuration. |

Never treat `not_attempted` or `error` as verified. A failed verification should not be silently converted into a successful decision.

## Verify with a trusted public key

```python
from pathlib import Path
from jwt_analyzer import verify_with_public_key

compact_jwt = Path("token.txt").read_text(encoding="utf-8").strip()
public_key = Path("public.pem").read_text(encoding="utf-8")

assessment = verify_with_public_key(
    compact_jwt,
    public_key,
    algorithms=["RS256"],
    issuer="https://issuer.example",
    audience="example-api",
)

if assessment.verification_status.value != "verified":
    raise ValueError(f"JWT was not verified: {assessment.errors}")
```

Important:

- The key must come from a trusted source; do not accept an attacker-supplied key as the trust anchor.
- `algorithms` must be a non-empty explicit allowlist.
- This public API documents support for asymmetric algorithms in its verifier. Do not assume that an HMAC algorithm is accepted by this function.
- If `issuer` or `audience` is omitted, that claim is not validated by this call.
- `leeway` is available for explicitly configured clock skew; keep it as small as policy permits.

## Verify through JWKS

JWKS is a JSON Web Key Set published by an issuer. Retrieve it only from an expected, trusted HTTPS URL. Validate the identity-provider configuration, issuer, key selection, TLS trust, and expected algorithms.

JWT Analyzer includes `verify-jwks` and its documentation describes guarded JWKS fetching. Do not disable TLS verification to work around certificate issues. Do not point a verifier at arbitrary URLs supplied by an untrusted token or user.

## Why a valid signature is not enough

A cryptographically valid token may still be inappropriate for a request. Examples:

- Its `aud` claim identifies a different API.
- Its `iss` is not an issuer trusted by this application.
- It is expired or not yet valid.
- It lacks a required claim.
- The subject's account is disabled.
- Its scopes or role do not allow this operation.
- The token is replayed in a context that requires one-time use.

Enforce these conditions in the consuming application, even if JWT Analyzer reports a verified signature.

## Handling failures

Treat malformed input as invalid input, cryptographic rejection as a failed verification result, and infrastructure/key-loading issues as errors requiring investigation. Do not automatically retry a failing token with weaker algorithms or alternate untrusted keys.

---

**Back:** [JWT Fundamentals](JWT-Fundamentals) · **Next:** [Python API](Python-API)