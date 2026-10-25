Contributions are welcome when they improve correctness, security, clarity, test coverage, or usability without weakening the trust boundaries of JWT Analyzer.

**Wiki navigation:** [Home](Home) · [Architecture](Architecture) · [Testing and Quality](Testing-and-Quality) · [Security and Responsible Use](Security-and-Responsible-Use)

## Before opening a pull request

1. Search existing [issues](https://github.com/ItsWanheda/jwt-analyzer/issues) and pull requests to avoid duplicate work.
2. For major changes, open an issue or discuss the design first.
3. Keep changes scoped; avoid unrelated refactors.
4. Add tests that reproduce the problem or lock in the intended behavior.
5. Update user documentation, the changelog, and relevant migration notes.
6. Run the checks that apply to your changes and report the results honestly.

## Set up a development environment

```bash
git clone https://github.com/ItsWanheda/jwt-analyzer.git
cd jwt-analyzer
python -m venv .venv
```

Activate the environment, then install development dependencies:

```bash
python -m pip install -e ".[dev]"
python -m pytest
```

The v2 work is developed on `v2.0.0` and follow-up branches. Check the current branch and repository guidance before editing. Do not assume the default branch is the correct target for a v2-specific change.

## Code quality expectations

- Use clear, maintainable Python and appropriate type hints for new public functions.
- Follow the existing formatting and lint configuration in `pyproject.toml`.
- Keep error handling predictable and avoid exposing secrets or raw tokens through exceptions and logs.
- Prefer explicit configuration and safe defaults over implicit inference.
- Do not introduce insecure TLS bypasses, unbounded resource use, or unsafe URL fetching.
- Treat token values, claim content, and report text as untrusted data.
- Keep public API contracts and CLI behavior documented.

## Security changes need regression tests

When modifying parsing, verification, JWKS fetching, reports, or the HTTP service, add negative tests as well as happy-path tests. Consider malformed input, invalid signatures, algorithm/key mismatches, private network addresses, redirects, oversized responses, timeouts, output escaping, and sensitive-data redaction where applicable.

A `kid` or `alg=none` heuristic must not be described as proof of a remote exploit. Cryptographic verification must use explicit algorithm constraints and trusted key material.

## Suggested local checks

```bash
python -m pytest
ruff check jwt_analyzer
ruff format --check jwt_analyzer
mypy jwt_analyzer
bandit -r jwt_analyzer -c pyproject.toml
```

Run package build checks for packaging changes:

```bash
python -m build
python -m twine check dist/*
```

Record what was run and any limitations. The full project release checklist may require additional checks beyond this local set.

## Commit and pull request hygiene

Use concise imperative commit subjects, for example:

```text
fix: keep token-only findings non-conclusive
 test: cover malformed JWK input
 docs: clarify v2 verification status
```

Open the pull request against the intended base branch, describe **what changed and why**, list tests run, identify compatibility or security implications, and link related issues. Keep credentials, tokens, generated reports, caches, build output, and unrelated changes out of the commit.

## Reporting bugs

Include:

- OS and Python version.
- Exact command or public API call.
- Expected and actual behavior.
- Minimal sanitized reproduction steps.
- Relevant logs with secrets and personal data removed.

Potential vulnerabilities should be sent privately according to [`SECURITY.md`](https://github.com/ItsWanheda/jwt-analyzer/blob/main/SECURITY.md), not disclosed first in a public issue.

---

**Back:** [Troubleshooting](Troubleshooting) · **Next:** [FAQ](FAQ)