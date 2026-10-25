<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>JWT Analyzer Wiki</span></h1><p><span>Welcome to the official documentation for </span><strong><span>JWT Analyzer</span></strong><span>, an open-source JSON Web Token (JWT) security analysis toolkit developed by </span><a href="https://github.com/ItsWanheda"><span>ItsWanheda</span></a><span>.</span></p><p><span>JWT Analyzer helps security researchers, penetration testers, developers, and defensive security teams inspect JWTs, investigate potential implementation weaknesses, perform controlled security tests, and understand token-related risks.</span></p><p><strong><span>Repository:</span></strong><span> </span><a href="https://github.com/ItsWanheda/JWT-Analyzer"><span>https://github.com/ItsWanheda/JWT-Analyzer</span></a></p><p><strong><span>License:</span></strong><span> MIT</span></p><p><strong><span>Primary language:</span></strong><span> Python</span></p><p><strong><span>Current development line:</span></strong><span> v2.0.0 development</span></p><div><hr></div><h2><span>What is JWT Analyzer?</span></h2><p><span>JSON Web Tokens are widely used to represent claims between applications and services. Incorrect token validation, weak signing secrets, unsafe key selection, and improper authorization checks can introduce security vulnerabilities.</span></p><p><span>JWT Analyzer provides a collection of tools for examining tokens and investigating potential weaknesses in JWT-based authentication systems.</span></p><p><span>Rather than treating token decoding as proof of security, the project separates structural inspection from cryptographic verification and security assessment.</span></p><h2><span>What can you do with it?</span></h2><ul><li><p><strong><span>Inspect JWTs:</span></strong><span> Examine token headers, payload claims, and time-related fields.</span></p></li><li><p><strong><span>Audit tokens:</span></strong><span> Run a collection of available security checks and generate reports.</span></p></li><li><p><strong><span>Investigate algorithm handling:</span></strong><span> Identify suspicious algorithm declarations and potential algorithm-policy weaknesses.</span></p></li><li><p><strong><span>Examine </span></strong><code><strong><span>kid</span></strong></code><strong><span> headers:</span></strong><span> Investigate potentially unsafe key identifiers and injection-related indicators.</span></p></li><li><p><strong><span>Assess signing-secret strength:</span></strong><span> Test symmetric signing secrets against authorized wordlists.</span></p></li><li><p><strong><span>Verify signatures:</span></strong><span> Verify tokens using trusted public keys or supported JWKS endpoints.</span></p></li><li><p><strong><span>Compare tokens:</span></strong><span> Identify differences between token headers and claims.</span></p></li><li><p><strong><span>Generate test tokens:</span></strong><span> Construct controlled test tokens for authorized security assessments.</span></p></li><li><p><strong><span>Integrate programmatically:</span></strong><span> Use the v2 Python API for structured token inspection and verification.</span></p></li><li><p><strong><span>Explore service integration:</span></strong><span> Use the optional HTTP API and browser dashboard available in the v2 development line.</span></p></li></ul><p><span>Availability, behavior, and release status depend on the selected version. Consult the relevant documentation before relying on a feature in a production workflow.</span></p><h2><span>Documentation</span></h2><h3><span>Getting started</span></h3><ul><li><p><a href="https://chatgpt.com/c/Getting-Started"><strong><span>Getting Started</span></strong></a><span> — Installation, prerequisites, and your first analysis.</span></p></li><li><p><a href="https://chatgpt.com/c/Installation"><strong><span>Installation</span></strong></a><span> — Python environments, source installation, dependencies, and Docker.</span></p></li><li><p><a href="https://chatgpt.com/c/CLI-Reference"><strong><span>CLI Reference</span></strong></a><span> — Commands, arguments, output formats, and exit behavior.</span></p></li></ul><h3><span>Security analysis</span></h3><ul><li><p><a href="https://chatgpt.com/c/Security-Checks"><strong><span>Security Checks</span></strong></a><span> — What the checks examine and how to interpret their findings.</span></p></li><li><p><a href="https://chatgpt.com/c/JWT-Fundamentals"><strong><span>JWT Fundamentals</span></strong></a><span> — JWT structure, claims, signatures, and common validation mistakes.</span></p></li><li><p><a href="https://chatgpt.com/c/Verification-and-Trust"><strong><span>Verification and Trust</span></strong></a><span> — Signature verification, algorithm allowlists, trusted keys, issuer, and audience.</span></p></li><li><p><a href="https://chatgpt.com/c/Security-and-Responsible-Use"><strong><span>Security and Responsible Use</span></strong></a><span> — Authorization boundaries, safe testing, sensitive data, and reporting.</span></p></li></ul><h3><span>Development and integration</span></h3><ul><li><p><a href="https://chatgpt.com/c/Python-API"><strong><span>Python API</span></strong></a><span> — Importing the package and using structured assessments.</span></p></li><li><p><a href="https://chatgpt.com/c/HTTP-API-and-Dashboard"><strong><span>HTTP API and Dashboard</span></strong></a><span> — Optional service setup, endpoints, authentication, and deployment precautions.</span></p></li><li><p><a href="https://chatgpt.com/c/Architecture"><strong><span>Architecture</span></strong></a><span> — Repository structure and major components.</span></p></li><li><p><a href="https://chatgpt.com/c/Testing-and-Quality"><strong><span>Testing and Quality</span></strong></a><span> — Test execution, linting, type checking, and security checks.</span></p></li></ul><h3><span>Project lifecycle</span></h3><ul><li><p><a href="https://chatgpt.com/c/Roadmap"><strong><span>Roadmap</span></strong></a><span> — v2 milestones, current priorities, and future development.</span></p></li><li><p><a href="https://chatgpt.com/c/Migration-to-v2"><strong><span>Migration to v2</span></strong></a><span> — Compatibility considerations and migration guidance.</span></p></li><li><p><a href="https://chatgpt.com/c/Troubleshooting"><strong><span>Troubleshooting</span></strong></a><span> — Common setup, token parsing, verification, and service issues.</span></p></li><li><p><a href="https://chatgpt.com/c/Contributing"><strong><span>Contributing</span></strong></a><span> — Development workflow, code quality, and pull request expectations.</span></p></li><li><p><a href="https://chatgpt.com/c/FAQ"><strong><span>FAQ</span></strong></a><span> — Answers to common questions.</span></p></li></ul><p><em><span>The links above are intended as Wiki page links. Create the corresponding pages as the documentation grows.</span></em></p><div><hr></div><h2><span>Quick start</span></h2><h3><span>1. Install the project</span></h3><p><span>Clone the repository and install its development dependencies:</span></p><pre><code><span>git clone https://github.com/ItsWanheda/JWT-Analyzer.git
cd JWT-Analyzer
python -m pip install -e ".<span>[dev]</span>"</span></code></pre><p><span>Python 3.9 or newer is specified by the project metadata. Use a virtual environment when possible.</span></p><h3><span>2. Analyze a token</span></h3><p><span>Place an authorized test token in a local file and run:</span></p><pre><code><span>jwt-analyzer audit --token-file token.txt</span></code></pre><p><span>When working directly from the source checkout, you can also use:</span></p><pre><code><span>python main.py audit --token-file token.txt</span></code></pre><h3><span>3. Generate a report</span></h3><p><span>For machine-readable JSON output:</span></p><pre><code><span>jwt-analyzer audit \
  --token-file token.txt \
  --output reports/audit \
  --format json</span></code></pre><p><span>For an HTML report:</span></p><pre><code><span>jwt-analyzer audit \
  --token-file token.txt \
  --output reports/audit \
  --format html</span></code></pre><p><span>Refer to the CLI Reference for the exact options supported by your installed version.</span></p><div><hr></div><h2><span>Understanding results</span></h2><p><span>JWT Analyzer is a security assessment tool, not an oracle that can determine the complete security of an application from a token alone.</span></p><p><span>Keep these distinctions in mind:</span></p>
Result or observation | What it means
-- | --
Token decoded successfully | The token's structure could be inspected; its signature has not necessarily been verified.
Suspicious alg value | An algorithm-handling concern may warrant further investigation.
Suspicious kid value | A potentially unsafe key identifier deserves review; the value alone does not prove injection.
Weak secret discovered | The tested signing secret was found in the supplied candidate set.
Signature verified | The signature passed the selected verification procedure; application authorization still requires separate validation.
Expiration claim appears valid | Time-related claims were examined; this does not independently establish trust or authorization.
No findings reported | The checks performed did not report an issue; this does not establish that the target is secure.

<p><span>Always consider the target application's verification configuration, trusted key sources, issuer and audience policies, and authorization logic.</span></p><h2><span>Security principles</span></h2><p><span>JWT Analyzer is designed to support responsible security testing and transparent interpretation of results.</span></p><ul><li><p><strong><span>Inspection is not verification.</span></strong><span> Decoding a token does not establish authenticity.</span></p></li><li><p><strong><span>Verification is not authorization.</span></strong><span> A valid signature does not automatically grant access to a resource.</span></p></li><li><p><strong><span>Use explicit algorithms.</span></strong><span> Verification should use a deliberate, trusted algorithm allowlist.</span></p></li><li><p><strong><span>Trust key sources deliberately.</span></strong><span> Public keys and JWKS endpoints must come from appropriate trusted sources.</span></p></li><li><p><strong><span>Protect sensitive information.</span></strong><span> JWT payloads may contain personal information, credentials, internal identifiers, or other confidential claims.</span></p></li><li><p><strong><span>Treat findings as evidence.</span></strong><span> Confirm suspected weaknesses against the relevant implementation and configuration.</span></p></li><li><p><strong><span>Test only with authorization.</span></strong><span> Use systems, tokens, and environments for which you have permission.</span></p></li></ul><p><span>Read </span><a href="https://chatgpt.com/c/Security-and-Responsible-Use"><span>Security and Responsible Use</span></a><span> before conducting active assessments.</span></p><h2><span>Development status</span></h2><p><span>JWT Analyzer v2 introduces a more structured public Python API and normalized assessment models while continuing to evolve the project's security-testing capabilities.</span></p><p><span>The repository identifies </span><code><span>v2.0.0.dev0</span></code><span> as development work rather than a stable release. The v2 release must not be considered production-ready solely because individual milestones or pull requests have been completed.</span></p><p><span>Consult the </span><a href="https://chatgpt.com/c/Roadmap"><span>Roadmap</span></a><span>, </span><a href="https://chatgpt.com/c/Migration-to-v2"><span>Migration to v2</span></a><span>, and the repository's release notes for current implementation status and compatibility details.</span></p><h2><span>Contributing</span></h2><p><span>Contributions are welcome.</span></p><p><span>Before submitting a change:</span></p><ol start="1"><li><p><span>Read the repository's </span><code><span>CONTRIBUTING.md</span></code><span>.</span></p></li><li><p><span>Review existing issues and pull requests.</span></p></li><li><p><span>Add or update tests for behavioral changes.</span></p></li><li><p><span>Run the relevant quality and security checks.</span></p></li><li><p><span>Document security-sensitive behavior and compatibility changes.</span></p></li><li><p><span>Submit a focused pull request with a clear explanation of the change.</span></p></li></ol><p><span>Please report potential vulnerabilities according to the repository's </span><code><span>SECURITY.md</span></code><span> policy rather than publishing exploitable details in a public issue.</span></p><h2><span>Project links</span></h2><ul><li><p><strong><span>Source code:</span></strong><span> </span><a href="https://github.com/ItsWanheda/JWT-Analyzer"><span>https://github.com/ItsWanheda/JWT-Analyzer</span></a></p></li><li><p><strong><span>Issues and bug reports:</span></strong><span> </span><a href="https://github.com/ItsWanheda/JWT-Analyzer/issues"><span>https://github.com/ItsWanheda/JWT-Analyzer/issues</span></a></p></li><li><p><strong><span>Changelog:</span></strong><span> </span><a href="https://github.com/ItsWanheda/JWT-Analyzer/blob/main/CHANGELOG.md"><span>https://github.com/ItsWanheda/JWT-Analyzer/blob/main/CHANGELOG.md</span></a></p></li><li><p><strong><span>Security policy:</span></strong><span> </span><a href="https://github.com/ItsWanheda/JWT-Analyzer/blob/main/SECURITY.md"><span>https://github.com/ItsWanheda/JWT-Analyzer/blob/main/SECURITY.md</span></a></p></li><li><p><strong><span>Contribution guidelines:</span></strong><span> </span><a href="https://github.com/ItsWanheda/JWT-Analyzer/blob/main/CONTRIBUTING.md"><span>https://github.com/ItsWanheda/JWT-Analyzer/blob/main/CONTRIBUTING.md</span></a></p></li><li><p><strong><span>Migration guide:</span></strong><span> </span><a href="https://github.com/ItsWanheda/JWT-Analyzer/blob/main/docs/MIGRATING_TO_V2.md"><span>https://github.com/ItsWanheda/JWT-Analyzer/blob/main/docs/MIGRATING_TO_V2.md</span></a></p></li><li><p><strong><span>v2 roadmap:</span></strong><span> </span><a href="https://github.com/ItsWanheda/JWT-Analyzer/blob/main/docs/V2_ROADMAP.md"><span>https://github.com/ItsWanheda/JWT-Analyzer/blob/main/docs/V2_ROADMAP.md</span></a></p></li><li><p><strong><span>HTTP service documentation:</span></strong><span> </span><a href="https://github.com/ItsWanheda/JWT-Analyzer/blob/main/docs/HTTP_SERVICE.md"><span>https://github.com/ItsWanheda/JWT-Analyzer/blob/main/docs/HTTP_SERVICE.md</span></a></p></li></ul><div><hr></div><p><strong><span>JWT Analyzer — Inspect tokens. Investigate weaknesses. Verify deliberately.</span></strong></p><p><span>Built for security practitioners who need more than a decoded JWT.</span></p></body></html><!--EndFragment-->
</body>
</html># JWT Analyzer Wiki

Welcome to the official documentation for **JWT Analyzer**, an open-source JSON Web Token (JWT) security analysis toolkit developed by [[ItsWanheda](https://github.com/ItsWanheda)](https://github.com/ItsWanheda).

JWT Analyzer helps security researchers, penetration testers, developers, and defensive security teams inspect JWTs, investigate potential implementation weaknesses, perform controlled security tests, and understand token-related risks.

**Repository:** https://github.com/ItsWanheda/JWT-Analyzer

**License:** MIT

**Primary language:** Python

**Current development line:** v2.0.0 development

---

## What is JWT Analyzer?

JSON Web Tokens are widely used to represent claims between applications and services. Incorrect token validation, weak signing secrets, unsafe key selection, and improper authorization checks can introduce security vulnerabilities.

JWT Analyzer provides a collection of tools for examining tokens and investigating potential weaknesses in JWT-based authentication systems.

Rather than treating token decoding as proof of security, the project separates structural inspection from cryptographic verification and security assessment.

## What can you do with it?

- **Inspect JWTs:** Examine token headers, payload claims, and time-related fields.
- **Audit tokens:** Run a collection of available security checks and generate reports.
- **Investigate algorithm handling:** Identify suspicious algorithm declarations and potential algorithm-policy weaknesses.
- **Examine `kid` headers:** Investigate potentially unsafe key identifiers and injection-related indicators.
- **Assess signing-secret strength:** Test symmetric signing secrets against authorized wordlists.
- **Verify signatures:** Verify tokens using trusted public keys or supported JWKS endpoints.
- **Compare tokens:** Identify differences between token headers and claims.
- **Generate test tokens:** Construct controlled test tokens for authorized security assessments.
- **Integrate programmatically:** Use the v2 Python API for structured token inspection and verification.
- **Explore service integration:** Use the optional HTTP API and browser dashboard available in the v2 development line.

Availability, behavior, and release status depend on the selected version. Consult the relevant documentation before relying on a feature in a production workflow.

## Documentation

### Getting started

- **[[Getting Started](https://chatgpt.com/c/Getting-Started)](Getting-Started)** — Installation, prerequisites, and your first analysis.
- **[[Installation](https://chatgpt.com/c/Installation)](Installation)** — Python environments, source installation, dependencies, and Docker.
- **[[CLI Reference](https://chatgpt.com/c/CLI-Reference)](CLI-Reference)** — Commands, arguments, output formats, and exit behavior.

### Security analysis

- **[[Security Checks](https://chatgpt.com/c/Security-Checks)](Security-Checks)** — What the checks examine and how to interpret their findings.
- **[[JWT Fundamentals](https://chatgpt.com/c/JWT-Fundamentals)](JWT-Fundamentals)** — JWT structure, claims, signatures, and common validation mistakes.
- **[[Verification and Trust](https://chatgpt.com/c/Verification-and-Trust)](Verification-and-Trust)** — Signature verification, algorithm allowlists, trusted keys, issuer, and audience.
- **[[Security and Responsible Use](https://chatgpt.com/c/Security-and-Responsible-Use)](Security-and-Responsible-Use)** — Authorization boundaries, safe testing, sensitive data, and reporting.

### Development and integration

- **[[Python API](https://chatgpt.com/c/Python-API)](Python-API)** — Importing the package and using structured assessments.
- **[[HTTP API and Dashboard](https://chatgpt.com/c/HTTP-API-and-Dashboard)](HTTP-API-and-Dashboard)** — Optional service setup, endpoints, authentication, and deployment precautions.
- **[[Architecture](https://chatgpt.com/c/Architecture)](Architecture)** — Repository structure and major components.
- **[[Testing and Quality](https://chatgpt.com/c/Testing-and-Quality)](Testing-and-Quality)** — Test execution, linting, type checking, and security checks.

### Project lifecycle

- **[[Roadmap](https://chatgpt.com/c/Roadmap)](Roadmap)** — v2 milestones, current priorities, and future development.
- **[[Migration to v2](https://chatgpt.com/c/Migration-to-v2)](Migration-to-v2)** — Compatibility considerations and migration guidance.
- **[[Troubleshooting](https://chatgpt.com/c/Troubleshooting)](Troubleshooting)** — Common setup, token parsing, verification, and service issues.
- **[[Contributing](https://chatgpt.com/c/Contributing)](Contributing)** — Development workflow, code quality, and pull request expectations.
- **[[FAQ](https://chatgpt.com/c/FAQ)](FAQ)** — Answers to common questions.

*The links above are intended as Wiki page links. Create the corresponding pages as the documentation grows.*

---

## Quick start

### 1. Install the project

Clone the repository and install its development dependencies:

```bash
git clone https://github.com/ItsWanheda/JWT-Analyzer.git
cd JWT-Analyzer
python -m pip install -e ".[dev]"
```

Python 3.9 or newer is specified by the project metadata. Use a virtual environment when possible.

### 2. Analyze a token

Place an authorized test token in a local file and run:

```bash
jwt-analyzer audit --token-file token.txt
```

When working directly from the source checkout, you can also use:

```bash
python main.py audit --token-file token.txt
```

### 3. Generate a report

For machine-readable JSON output:

```bash
jwt-analyzer audit \
  --token-file token.txt \
  --output reports/audit \
  --format json
```

For an HTML report:

```bash
jwt-analyzer audit \
  --token-file token.txt \
  --output reports/audit \
  --format html
```

Refer to the CLI Reference for the exact options supported by your installed version.

---

## Understanding results

JWT Analyzer is a security assessment tool, not an oracle that can determine the complete security of an application from a token alone.

Keep these distinctions in mind:

| Result or observation | What it means |
|---|---|
| Token decoded successfully | The token's structure could be inspected; its signature has not necessarily been verified. |
| Suspicious `alg` value | An algorithm-handling concern may warrant further investigation. |
| Suspicious `kid` value | A potentially unsafe key identifier deserves review; the value alone does not prove injection. |
| Weak secret discovered | The tested signing secret was found in the supplied candidate set. |
| Signature verified | The signature passed the selected verification procedure; application authorization still requires separate validation. |
| Expiration claim appears valid | Time-related claims were examined; this does not independently establish trust or authorization. |
| No findings reported | The checks performed did not report an issue; this does not establish that the target is secure. |

Always consider the target application's verification configuration, trusted key sources, issuer and audience policies, and authorization logic.

## Security principles

JWT Analyzer is designed to support responsible security testing and transparent interpretation of results.

- **Inspection is not verification.** Decoding a token does not establish authenticity.
- **Verification is not authorization.** A valid signature does not automatically grant access to a resource.
- **Use explicit algorithms.** Verification should use a deliberate, trusted algorithm allowlist.
- **Trust key sources deliberately.** Public keys and JWKS endpoints must come from appropriate trusted sources.
- **Protect sensitive information.** JWT payloads may contain personal information, credentials, internal identifiers, or other confidential claims.
- **Treat findings as evidence.** Confirm suspected weaknesses against the relevant implementation and configuration.
- **Test only with authorization.** Use systems, tokens, and environments for which you have permission.

Read [[Security and Responsible Use](https://chatgpt.com/c/Security-and-Responsible-Use)](Security-and-Responsible-Use) before conducting active assessments.

## Development status

JWT Analyzer v2 introduces a more structured public Python API and normalized assessment models while continuing to evolve the project's security-testing capabilities.

The repository identifies `v2.0.0.dev0` as development work rather than a stable release. The v2 release must not be considered production-ready solely because individual milestones or pull requests have been completed.

Consult the [[Roadmap](https://chatgpt.com/c/Roadmap)](Roadmap), [[Migration to v2](https://chatgpt.com/c/Migration-to-v2)](Migration-to-v2), and the repository's release notes for current implementation status and compatibility details.

## Contributing

Contributions are welcome.

Before submitting a change:

1. Read the repository's `CONTRIBUTING.md`.
2. Review existing issues and pull requests.
3. Add or update tests for behavioral changes.
4. Run the relevant quality and security checks.
5. Document security-sensitive behavior and compatibility changes.
6. Submit a focused pull request with a clear explanation of the change.

Please report potential vulnerabilities according to the repository's `SECURITY.md` policy rather than publishing exploitable details in a public issue.

## Project links

- **Source code:** https://github.com/ItsWanheda/JWT-Analyzer
- **Issues and bug reports:** https://github.com/ItsWanheda/JWT-Analyzer/issues
- **Changelog:** https://github.com/ItsWanheda/JWT-Analyzer/blob/main/CHANGELOG.md
- **Security policy:** https://github.com/ItsWanheda/JWT-Analyzer/blob/main/SECURITY.md
- **Contribution guidelines:** https://github.com/ItsWanheda/JWT-Analyzer/blob/main/CONTRIBUTING.md
- **Migration guide:** https://github.com/ItsWanheda/JWT-Analyzer/blob/main/docs/MIGRATING_TO_V2.md
- **v2 roadmap:** https://github.com/ItsWanheda/JWT-Analyzer/blob/main/docs/V2_ROADMAP.md
- **HTTP service documentation:** https://github.com/ItsWanheda/JWT-Analyzer/blob/main/docs/HTTP_SERVICE.md

---

**JWT Analyzer — Inspect tokens. Investigate weaknesses. Verify deliberately.**

Built for security practitioners who need more than a decoded JWT.