JWT Analyzer combines structural inspection with heuristic indicators and selected verification workflows. A result should be treated as evidence to investigate—not as a blanket verdict that a remote application is vulnerable or secure.

**Wiki navigation:** [Home](Home) · [CLI Reference](CLI-Reference) · [Verification and Trust](Verification-and-Trust) · [Security and Responsible Use](Security-and-Responsible-Use)

## Checks at a glance

| Check | What it observes | What it does **not** prove |
|---|---|---|
| `alg=none` indicator | The token header declares an unsigned algorithm. | That a server accepts the token or allows signature bypass. |
| Algorithm/key policy | An algorithm or key-selection pattern may deserve review. | That algorithm confusion is exploitable in the target. |
| Suspicious `kid` | The key ID resembles patterns sometimes associated with injection. | SQL injection, path traversal, or command execution. |
| Expiration claim | Whether `exp` is present and, in related parsing output, time information. | The target's complete lifetime policy or actual acceptance behavior. |
| Sensitive-data scan | Payload content resembles PII, credentials, or secret material. | That every match is valid; review context and false positives. |
| HMAC candidate check | A candidate wordlist secret matches the token signature. | That an asymmetric private key was recovered. |
| Public-key verification | Whether a token passes a selected cryptographic and configured claim-check path. | Application authorization or business-policy approval. |
| JWKS verification | Whether a compatible key from a trusted JWKS source verifies the token. | That an untrusted JWKS endpoint should be followed or that the token has permission. |
| Token diff | How two decoded payloads differ. | That either token is authentic or that a difference is an exploit. |

## `alg=none`

A decoded header containing `alg: "none"` is a meaningful policy-review indicator. It is not proof that a server accepts unsigned JWTs. To test a verifier, use a controlled target and confirm that it rejects tokens that do not meet the expected signature and algorithm policy.

**Recommended remediation:** configure a fixed, explicit allowlist of accepted algorithms and reject unsigned tokens unless a carefully designed protocol explicitly requires them.

## Algorithm confusion and key selection

The algorithm must be chosen by verifier policy, not blindly trusted from attacker-controlled token metadata. The key type must match the algorithm and trusted issuer configuration.

The `kid` header should be treated as an opaque identifier used to select from a fixed trusted key set. Never interpolate it directly into SQL, a shell command, or a filesystem path. If a heuristic flags a suspicious value, inspect the evidence and test the relevant implementation in an authorized environment.

## Expiry and claims

A token may carry `exp`, `nbf`, `iat`, `iss`, `aud`, `sub`, and application-specific claims. The meaning and enforcement of these values depend on the verifier and application.

- Require a suitable expiry policy and sensible maximum token lifetime.
- Validate `iss` against the expected issuer.
- Validate `aud` against the intended application or API.
- Validate time claims with the application's allowed clock skew.
- Treat roles, scopes, tenant IDs, and user identifiers as untrusted until verification and policy checks succeed.

## Sensitive data in a token

JWT payloads are typically encoded, not encrypted. Anyone who obtains a normal signed JWT can usually decode its header and payload. Avoid including passwords, access keys, private keys, payment data, or unnecessary personal data in claims.

Even when a tool redacts secret-like values, review the actual report before sharing it. Pattern scanners can have false positives and false negatives.

## Wordlist-based secret checking

The `brute-force` workflow is intended for authorized assessments of symmetric HMAC-signed tokens. It compares candidate values from a wordlist; success indicates that a candidate matches and the signing key should be considered compromised.

If a weak secret is found, rotate it, invalidate affected tokens as appropriate, and replace it with high-entropy key material. Keep wordlists controlled and avoid unbounded resource settings.

## Reporting findings responsibly

For each finding, record:

1. What the tool directly observed.
2. Confidence in that observation.
3. What additional evidence is required to prove target impact.
4. The target component and conditions tested.
5. A remediation recommendation.

Do not label an indicator as a confirmed vulnerability without independent evidence from the authorized target.

---

**Back:** [CLI Reference](CLI-Reference) · **Next:** [JWT Fundamentals](JWT-Fundamentals)