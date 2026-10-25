**Wiki navigation:** [Home](Home) · [Getting Started](Getting-Started) · [CLI Reference](CLI-Reference) · [Verification and Trust](Verification-and-Trust)

## Does decoding a token mean it is valid?

No. Decoding only reveals the token's structure and contents. It does not validate its signature, issuer, audience, expiry policy, or the application's authorization rules.

## What does `verification_status: "not_attempted"` mean?

It means the v2 API inspected the token but did not attempt cryptographic verification. This is the expected status from `inspect_token()`.

## Does an `alg=none` finding prove a bypass?

No. It confirms the token header declares `alg=none`. A server-side bypass can only be confirmed by testing the actual verifier in an authorized environment.

## Does a verified signature mean the request should be allowed?

No. The consuming application must still enforce issuer, audience, time, account status, role, scope, tenant, and resource-level policies as appropriate.

## Does JWT Analyzer encrypt JWT payloads?

No. JWT Analyzer analyzes tokens; it does not make a normal signed JWT confidential. Header and payload data in a conventional JWT can be decoded by anyone who has the token.

## Which commands should I start with?

Start with `audit` for a combined CLI assessment. Use `analyze` for parsing only, `security` for focused indicators, `diff` to compare payloads, or a verification command when you have trusted key material and know the intended policy. See [CLI Reference](CLI-Reference).

## Can it find weak HMAC secrets?

The `brute-force` command tests candidate values from a wordlist against supported symmetric HMAC JWTs. It does not recover RSA/ECDSA private keys. Only use it against authorized tokens and be mindful of the resource cost.

## Why is the HTTP API called experimental?

The repository documents it as an initial unreleased v2 slice. More independent security review, abuse testing, deployment guidance, schema coverage, and accessibility/E2E tests are listed as open work. Keep it local unless its limitations and network protections are fully understood.

## Is v2 ready for production?

The repository explicitly describes `2.0.0.dev0` as unreleased development work and says not to use the development branch as a production upgrade until release gates pass. Check the official release notes and security policy before changing production deployments.

## Does the tool store or log tokens?

The v2 `Assessment` does not retain or return the original compact token, and the HTTP service documentation says request bodies and results are not persisted or logged by that module. However, decoded claims and reports may contain sensitive data. Review logs, integrations, files, and your own wrappers rather than assuming every surrounding system is automatically safe.

## Can I use it against any public website?

No. Only test systems and tokens you own or are explicitly authorized to assess. Follow the scope, data-handling rules, and disclosure requirements agreed for the engagement.

## How do I report a vulnerability?

Follow the private disclosure process in the project's [`SECURITY.md`](https://github.com/ItsWanheda/jwt-analyzer/blob/main/SECURITY.md). Do not publish live tokens or exploit details in a public issue.

## Where can I see planned work?

Read [Roadmap](Roadmap) and the detailed [`docs/V2_ROADMAP.md`](https://github.com/ItsWanheda/jwt-analyzer/blob/main/docs/V2_ROADMAP.md).

---

**Back:** [Contributing](Contributing) · **Return:** [Home](Home)