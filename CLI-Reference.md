This page summarizes the documented command-line interface. Run each command with `--help` to confirm the exact options for your checked-out version.

**Wiki navigation:** [Home](Home) · [Installation](Installation) · [Security Checks](Security-Checks) · [Troubleshooting](Troubleshooting)

## Command overview

| Command | Purpose |
|---|---|
| `audit` | Run the main combined assessment workflow and optionally write a report. |
| `analyze` | Parse and display JWT header, payload, and expiry-related information. |
| `security` | Run focused token security indicators. |
| `brute-force` | Test candidate signing secrets against symmetric HMAC JWTs using a wordlist. |
| `diff` | Compare the payloads of two tokens. |
| `verify-rsa` | Verify a token with an explicitly supplied public key in PEM or JWK form. |
| `verify-jwks` | Verify a token using keys retrieved from a JWKS endpoint. |
| `forge` | Construct a modified token for an authorized test workflow. |

## Global options

The CLI documents these global options:

```text
--help
--version
--verbose, -v
--log-file PATH
```

Global options are typically placed before the command, for example:

```bash
python main.py --verbose audit --token-file token.txt
```

## `audit` — the main workflow

```bash
python main.py audit --token-file token.txt
```

Common options:

| Option | Meaning |
|---|---|
| `--token-file PATH` | Required path to the compact JWT text file. |
| `--wordlist PATH` | Use a specific wordlist for candidate-secret checks. |
| `--output BASENAME` / `-o BASENAME` | Write report output using this basename, without an extension. |
| `--format json\|html\|both` | Choose the report format. The default is JSON. |
| `--workers N` | Worker count for the parallel candidate-secret check. |
| `--skip-bruteforce` | Skip the wordlist-based secret check. |

Examples:

```bash
# Human-readable run with the default settings
python main.py audit --token-file token.txt

# JSON report for automation
python main.py audit --token-file token.txt --output reports/run-01 --format json

# HTML report
python main.py audit --token-file token.txt --output reports/run-01 --format html

# Both report formats, without the brute-force stage
python main.py audit --token-file token.txt --output reports/run-01 \
  --format both --skip-bruteforce
```

Treat generated reports as sensitive artifacts. Do not upload them to public CI logs or issue trackers without review and redaction.

## Individual commands

### `analyze`

```bash
python main.py analyze --token-file token.txt
```

Displays parsed token information. **This is not a signature verification operation.**

### `security`

```bash
python main.py security --token-file token.txt
```

Runs focused indicators for algorithm policy and suspicious `kid` values. See [Security Checks](Security-Checks) for interpretation and limitations.

### `brute-force`

```bash
python main.py brute-force --token-file token.txt \
  --wordlist utils/wordlists/common_secrets.txt --workers 8
```

This checks candidate secrets against symmetric HMAC algorithms such as HS256/HS384/HS512. It is not a method for cracking RSA or ECDSA private keys. Use only on tokens you are authorized to assess.

### `diff`

```bash
python main.py diff --token1 before.txt --token2 after.txt
```

Use it to identify additions, removals, and changed payload values. Remember that claims in either token remain untrusted unless independently verified.

### `verify-rsa`

```bash
python main.py verify-rsa --token-file token.txt --public-key public.pem
```

The README documents PEM public keys and JWK files. Use a trusted key and confirm the accepted algorithm and claim policy for your application.

### `verify-jwks`

```bash
python main.py verify-jwks --token-file token.txt \
  --jwks-url https://issuer.example/.well-known/jwks.json
```

TLS certificate verification must remain enabled. Do not use insecure TLS bypass flags; fix certificate trust configuration instead. JWKS URLs must be trusted and assessed within a controlled environment.

### `forge`

```bash
python main.py forge --help
```

The command supports creating custom token material for testing. Inspect `--help` for required input files and options. Do not use token forging to impersonate users, bypass access controls, or test systems without explicit authorization.

## Help is version-specific

The v2 branch keeps legacy CLI functionality while the public API and contracts evolve. Exact output fields, flags, and exit-code semantics may change before v2.0.0 is released. For dependable automation, pin a tested version, save golden fixtures, and review [Migration to v2](Migration-to-v2).

---

**Back:** [Installation](Installation) · **Next:** [Security Checks](Security-Checks)