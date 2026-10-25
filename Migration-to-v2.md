> **Important:** v2 is still documented as `2.0.0.dev0`, an unreleased development version. Keep production workloads on the supported stable line until a release candidate and release announcement are available.

**Wiki navigation:** [Home](Home) · [Roadmap](Roadmap) · [Python API](Python-API) · [CLI Reference](CLI-Reference)

## Recommended upgrade strategy

1. Pin the version currently used in production.
2. Set up v2 in a separate virtual environment or test container.
3. Run a representative fixture set through both versions.
4. Compare findings, report formats, and CI exit behavior.
5. Update consumers for intentional API, CLI, configuration, and output changes.
6. Test rollback before any production cutover.

Do not upgrade by simply replacing the installed files or assuming that matching command names imply matching output semantics.

## Initial v2 Python API

```python
from jwt_analyzer import inspect_token

assessment = inspect_token(compact_jwt)
print(assessment.to_dict())
```

`inspect_token()` performs structural inspection only. Its verification status is `not_attempted`; it does not validate the signature, issuer, audience, or remote server behavior. Decoded claims remain untrusted and may be sensitive.

Explicit verification is a separate API operation:

```python
from jwt_analyzer import verify_with_public_key

assessment = verify_with_public_key(
    compact_jwt,
    trusted_public_key_text,
    algorithms=["RS256"],
    issuer="https://issuer.example",
    audience="example-api",
)
```

Supply a trusted key and explicit algorithm allowlist. Add issuer/audience constraints that match the consuming application's policy.

## Migration checklist

| Area | v2 direction | Action for consumers |
|---|---|---|
| Python imports | Public `jwt_analyzer` namespace | Stop relying on undocumented internal imports such as `core.*`. |
| Assessment structure | Normalized `Assessment` and `Finding` models | Update consumers to use explicit fields and schema versioning. |
| Verification status | Explicit `not_attempted`, `verified`, `invalid`, or `error` states | Never infer verification from decoded claims. |
| Finding semantics | Token-only checks describe indicators and limitations | Revisit alert thresholds that previously treated heuristics as proof. |
| CLI and exit codes | Contracts may be revised before release | Re-test scripts, pipelines, and failure thresholds against exact v2 version. |
| JWKS TLS | TLS verification remains enabled | Remove references to insecure TLS bypass flags; fix certificates/trust roots. |
| Plugins | Versioned, explicit enablement is the direction | Do not rely on implicit plugin discovery or trust arbitrary plugin files. |
| HTTP service | Optional `.[service]` extra | Install deliberately and review authentication, Host allowlist, request limits, TLS, and proxy setup. |

## Pre-cutover validation

- [ ] Review the final v2 changelog and all breaking-change notes.
- [ ] Run the complete test suite on the supported Python versions.
- [ ] Build source and wheel distributions, then install them in a clean environment.
- [ ] Compare JSON/HTML/SARIF results and configured CI exit codes.
- [ ] Test valid, malformed, expired, wrong-key, wrong-algorithm, wrong-issuer, and wrong-audience cases.
- [ ] Verify that tokens, signing secrets, and sensitive claims do not leak into logs or artifacts.
- [ ] Test rollback to the pinned stable line.
- [ ] Confirm the deployment and dependency versions match the artifacts actually tested.

## Incomplete until the release candidate

The exact old/new command examples, removed/renamed options, output schema, and compatibility windows must be finalized against the release candidate. Consult the live [`docs/MIGRATING_TO_V2.md`](https://github.com/ItsWanheda/jwt-analyzer/blob/main/docs/MIGRATING_TO_V2.md) before making production changes.

---

**Back:** [Roadmap](Roadmap) · **Next:** [Troubleshooting](Troubleshooting)