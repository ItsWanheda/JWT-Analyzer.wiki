JWT Analyzer is intended for learning, defensive review, and authorized security testing. Only assess tokens, applications, endpoints, and infrastructure that you own or have explicit permission to test.

**Wiki navigation:** [Home](Home) · [Security Checks](Security-Checks) · [HTTP API and Dashboard](HTTP-API-and-Dashboard) · [Contributing](Contributing)

## Authorized testing only

Before testing, define the authorized target, permitted techniques, rate limits, test window, data-handling requirements, and reporting contact. Do not use JWT Analyzer to impersonate real users, bypass access controls, disrupt production services, or access data outside the agreed scope.

## Handle tokens as credentials

A JWT can be a bearer credential: anyone who obtains it may be able to use it until it expires or is revoked. Treat raw tokens, decoded claims, test outputs, and reports as sensitive material.

- Use synthetic or test-account tokens whenever possible.
- Never commit tokens, signing secrets, private keys, or sensitive reports to Git.
- Do not paste production tokens into public issue trackers, chats, screenshots, or online decoders.
- Redact tokens and sensitive claims before creating logs or artifacts.
- Restrict report permissions and delete test data when your engagement's retention period ends.

## Use the commands carefully

- **`audit`** can run multiple checks, including a wordlist-based signing-secret test; understand the cost before using it on large wordlists.
- **`brute-force`** should only be used against authorized tokens and with bounded resource settings.
- **`verify-jwks`** may contact the configured remote endpoint; use only trusted, expected HTTPS JWKS URLs.
- **`forge`** creates modified token material. Use it only for controlled validation of your own verifier or explicitly authorized targets.
- **HTTP API** should stay on loopback for local use. Remote mode requires explicit configuration and a protected network boundary; the service itself uses HTTP.

## Interpret results honestly

A token-only indicator does not prove a remote vulnerability. A successful signature check does not decide whether a user may access a resource. Verify behavior on a controlled target and independently enforce application authorization policy.

## Reporting a security issue

The repository's [`SECURITY.md`](https://github.com/ItsWanheda/jwt-analyzer/blob/main/SECURITY.md) asks potential vulnerabilities to be reported privately rather than posted as a public issue. Follow the repository's current disclosure instructions and include reproducible steps, impact analysis, and suggested remediation where practical. Avoid including live tokens or real personal data in the report.

## Safe contribution principles

Security changes should include regression tests and explain the threat model. In particular:

- Keep algorithm allowlists explicit.
- Keep TLS verification enabled.
- Bound input size, network work, and expensive computations.
- Avoid logging raw token material, secrets, and sensitive claims.
- Treat untrusted strings as data in reports and UIs, never as executable HTML.
- Do not auto-load untrusted plugins or fetch arbitrary URLs from token fields.

---

**Back:** [Testing and Quality](Testing-and-Quality) · **Next:** [Roadmap](Roadmap)