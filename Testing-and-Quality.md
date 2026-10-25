Use repeatable tests to protect the tool's security semantics, parser boundaries, packaging, and public API. A successful local command is useful evidence, but it is not by itself proof that every release gate is complete.

**Wiki navigation:** [Home](Home) · [Architecture](Architecture) · [Roadmap](Roadmap) · [Contributing](Contributing)

## Set up the test environment

```bash
python -m venv .venv
```

Activate the environment, then from the repository root run:

```bash
python -m pip install -e ".[dev]"
```

## Run tests

```bash
python -m pytest
```

For coverage output:

```bash
python -m pytest --cov --cov-report=term-missing
```

The configured test suite uses `tests/` and includes markers such as `slow` and `integration`. Network-dependent tests should be clearly marked and should not silently weaken assertions when a service is unavailable.

To skip explicitly marked slow tests:

```bash
python -m pytest -m "not slow"
```

## Static checks

The repository's development configuration includes Ruff, mypy, and Bandit. Run them against the intended scope:

```bash
ruff check jwt_analyzer
ruff format --check jwt_analyzer
mypy jwt_analyzer
bandit -r jwt_analyzer -c pyproject.toml
```

These commands may expose new findings or configuration limitations; report their actual results rather than assuming success. The configured checks currently emphasize the v2 public package, and the roadmap calls for broader required CI coverage.

## Build and inspect distributions

Packaging correctness is part of security and reliability. From a clean environment:

```bash
python -m build
python -m twine check dist/*
```

Then install the wheel into a **separate clean environment** and verify the command and import surface:

```bash
python -m pip install dist/*.whl
jwt-analyzer --version
python -c "from jwt_analyzer import inspect_token; print(inspect_token)"
```

On Windows, use the appropriate `py` launcher and PowerShell syntax for selecting a specific wheel. Do not test a package only from the repository directory, because local source files can hide missing packaged files.

## Security-focused regression cases

Prioritize tests for:

- Malformed and oversized compact tokens; invalid Base64URL/JSON and non-object header/payload values.
- `alg=none` and suspicious `kid` behavior staying classified as indicators, not confirmed remote exploits.
- Explicit algorithm allowlists and key/algorithm mismatch cases.
- Issuer, audience, expiry, not-before, and leeway behavior.
- JWKS TLS, redirects, destination validation, DNS/address edge cases, response limits, ambiguous keys, malformed JWKs, and caching.
- Report output escaping, sensitive-data redaction, and absence of raw token/signing-secret leaks.
- Bounded worker count, timeout, cancellation, and predictable cleanup for candidate-secret checks.
- HTTP authentication, Host validation, rate/body limits, safe error responses, and dashboard XSS regressions.
- Stable result schema, deterministic finding IDs/order, and CLI exit/output contracts.

## Release evidence

For a release candidate, record exact commands, Python versions, operating systems, test results, build artifacts, dependency/security scan results, and unresolved findings. The [Roadmap](Roadmap) lists the project-defined acceptance gates. Do not claim a milestone is complete merely because tests exist; demonstrate that they ran and passed on the relevant commit.

---

**Back:** [Architecture](Architecture) · **Next:** [Security and Responsible Use](Security-and-Responsible-Use)