Use this page to narrow down common setup and runtime problems. Exact command options can differ by version; run `--help` before assuming a flag exists.

**Wiki navigation:** [Home](Home) · [Installation](Installation) · [CLI Reference](CLI-Reference) · [HTTP API and Dashboard](HTTP-API-and-Dashboard)

## The command is not found

Activate the virtual environment where JWT Analyzer was installed. Check that the package installation completed successfully:

```bash
python -m pip show jwt-analyzer
python main.py --help
```

On Windows, try `py` for Python commands. If the console script is missing, reinstall from the repository root with the active environment:

```bash
python -m pip install -e ".[dev]"
```

## Import errors

- Confirm the active Python interpreter belongs to the virtual environment.
- Install dependencies in that same environment.
- Run commands from the project root when using `python main.py`.
- Avoid importing internal `core.*` modules from external applications; v2's supported public surface is `jwt_analyzer`.

## Token cannot be parsed

Check that the input is a compact JWT, typically three dot-separated segments. Remove explanatory text, quotes added by a shell, and line wrapping. Do not share a live credential in an issue to demonstrate the problem; use a synthetic token or provide a redacted reproduction.

The parser enforces input limits and may reject malformed Base64URL/JSON or unexpected JSON types. Do not disable limits to make malformed input pass.

## PowerShell token files or UTF-8 BOMs

Some PowerShell file-writing behaviors may include a UTF-8 byte-order mark. The project's current text-file helpers use BOM-aware UTF-8 decoding, but the safest reproducible input is a plain text file containing only the compact token. Check for accidental quotes or extra text as well.

## JWKS verification fails

Confirm all of the following before changing security settings:

1. The URL is the expected trusted issuer's HTTPS JWKS endpoint.
2. TLS certificate validation succeeds in the environment.
3. The network can reach the endpoint and any proxy configuration is correct.
4. The token's `kid` selects a compatible key in the returned key set.
5. The algorithm and key type match the verifier's expected policy.
6. The issuer publishes a valid JWKS response within the tool's size and format limits.

Do not disable TLS verification or point the fetcher at an arbitrary URL as a workaround. If DNS, certificate, or endpoint behavior is ambiguous, stop and investigate the trust boundary.

## The result says `not_attempted`

That is expected after `inspect_token()`: it deliberately does not verify signatures. Use a separate verification operation with a trusted key and explicit algorithms, then enforce issuer/audience and application authorization policy.

## A finding looks severe but may be a false positive

Read the finding description, evidence, confidence, and recommendation. Sensitive-data pattern scanners can match innocent data; token-only indicators do not prove that a target server is vulnerable. Reproduce the behavior against an authorized test target before writing a definitive vulnerability report.

## Report contains sensitive values

Treat decoded claims as sensitive. Restrict report access, redact values before sharing, and remove exposed artifacts from public locations. If a signing secret is found, consider it compromised: rotate it and invalidate affected tokens according to the application's incident process.

## HTTP service refuses to start remotely

Remote binding is deliberately restricted. Review `docs/HTTP_SERVICE.md` and provide the explicit remote opt-in, a bearer token of at least 32 characters, and exact `--allowed-host` entries. Do not use wildcard hosts. Put the plain-HTTP service behind a TLS-terminating proxy or keep it on a private, access-controlled network.

## Tests fail locally

Capture the exact Python version, OS, command, and failing test name. Recreate the issue in a clean virtual environment and run only the relevant test before running the full suite. Do not suppress a failing security assertion merely to get a green run.

If the problem persists, search existing [Issues](https://github.com/ItsWanheda/jwt-analyzer/issues) first. For a suspected security vulnerability, follow the private reporting process in [`SECURITY.md`](https://github.com/ItsWanheda/jwt-analyzer/blob/main/SECURITY.md) rather than opening a public issue with exploit details.

---

**Back:** [Migration to v2](Migration-to-v2) · **Next:** [Contributing](Contributing)