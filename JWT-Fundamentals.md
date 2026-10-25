This page provides the minimum background needed to interpret JWT Analyzer output correctly.

**Wiki navigation:** [Home](Home) · [Security Checks](Security-Checks) · [Verification and Trust](Verification-and-Trust)

## What is a JWT?

A compact signed JSON Web Token commonly has three Base64URL-encoded segments separated by dots:

```text
header.payload.signature
```

- **Header:** metadata such as the algorithm (`alg`) and key identifier (`kid`).
- **Payload:** claims such as issuer (`iss`), audience (`aud`), subject (`sub`), and expiry (`exp`).
- **Signature:** cryptographic material used to verify integrity and origin under a particular key and algorithm.

A token may be syntactically malformed, unsigned, or signed using different algorithm families. Never infer trust from appearance alone.

## Encoding is not encryption

Base64URL encoding is a representation format, not confidentiality. In a conventional signed JWT, the header and payload can be decoded by anyone holding the token. Signing helps detect modification; it does not hide the claims.

Do not put secrets or unnecessary sensitive data in claims. If confidentiality is required, choose a design that provides encryption and manage keys appropriately.

## Common claims

| Claim | Typical purpose | Validation question |
|---|---|---|
| `iss` | Issuer identifier | Is this exactly the issuer the application trusts? |
| `sub` | Subject identifier | Is the subject meaningful and allowed for this request? |
| `aud` | Intended recipient | Is this token meant for this API/service? |
| `exp` | Expiration time | Has the token expired, and is a bounded lifetime required? |
| `nbf` | Not-before time | Is the token valid yet under the configured clock-skew policy? |
| `iat` | Issued-at time | Is the issuance time plausible and permitted by policy? |
| `jti` | Token identifier | Is uniqueness/replay prevention needed and actually enforced? |

JWT specifications do not automatically define how an application must authorize a user. The application must implement the relevant policy.

## Algorithm families

- **HMAC algorithms** (for example HS256) use a shared secret to sign and verify. Every party that can verify using the shared secret can also create valid signatures.
- **RSA and ECDSA algorithms** use a private key to sign and a corresponding public key to verify.
- **EdDSA / OKP keys** have their own key types and algorithm constraints.
- **`none`** denotes an unsecured JWT profile without a cryptographic signature. A system that expects signed tokens should reject it.

The accepted algorithm list must come from trusted verifier configuration, not only from the untrusted `alg` header.

## The `kid` header

`kid` is a key identifier used to help select a key. It is not a trusted path, SQL fragment, command, or URL. The verifier should map it to a key in a fixed and trusted key set. If the header contains values that look like injection payloads, that is an indicator for review—not proof of exploitability.

## What JWT Analyzer can tell you

JWT Analyzer can parse token structure, surface token-only security indicators, scan for sensitive patterns, compare payloads, test candidate HMAC secrets, and perform selected public-key/JWKS verification workflows.

It cannot determine authorization policy from the token alone or prove a remote server is vulnerable merely because a token contains a suspicious value.

**Rule of thumb:** decode to inspect, verify to establish cryptographic validity, then apply application policy to decide access.

---

**Back:** [Security Checks](Security-Checks) · **Next:** [Verification and Trust](Verification-and-Trust)