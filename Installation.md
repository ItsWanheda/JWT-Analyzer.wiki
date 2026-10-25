# Installation

> Choose the installation route that matches your goal. The v2 development branch is **not** a stable production release.

**Wiki navigation:** [Home](Home) · [Getting Started](Getting-Started) · [CLI Reference](CLI-Reference)

## Requirements

- Python 3.9 or newer.
- A supported operating system with a working Python environment.
- Network access only when installing dependencies or running checks that contact a remote JWKS endpoint.

The project metadata lists support through Python 3.14. Use an isolated virtual environment to avoid conflicts with system packages.

## Option A — Install the v2 development branch

```bash
git clone --branch v2.0.0 https://github.com/ItsWanheda/jwt-analyzer.git
cd jwt-analyzer
python -m venv .venv
```

Activate it and install the development extra.

**Windows PowerShell**

```powershell
.\.venv\Scripts\Activate.ps1
py -m pip install --upgrade pip
py -m pip install -e ".[dev]"
```

**macOS / Linux**

```bash
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
```

The editable install makes the checked-out source importable and installs the tooling used for development and tests.

## Option B — Install runtime dependencies from source

If you are working with a checkout and only need the legacy CLI dependencies, the repository also documents:

```bash
python -m pip install -r requirements.txt
```

For current v2 development, the project metadata and editable install above are the preferred source of truth for package extras.

## Optional HTTP API and dashboard

The web service is not required for the CLI or Python package. Install its extra only when needed:

```bash
python -m pip install -e ".[service]"
```

See [HTTP API and Dashboard](HTTP-API-and-Dashboard) for startup and security guidance.

## Docker

The repository includes Docker-related files and Compose profiles. First inspect the repository's current `Dockerfile`, `docker-compose.yml`, and `.env.example`; profile names and volume paths can depend on the checked-out version.

A documented audit profile example is:

```bash
docker compose --profile audit run --rm jwt-analyzer \
  audit --token-file /tokens/jwt.txt
```

Make sure the token path exists **inside the container**, not merely on the host. Mount only the files the container needs and avoid baking secrets into an image.

## Verify the installation

```bash
python main.py --version
python main.py --help
python main.py audit --help
```

If you installed the console entry point, this should also work:

```bash
jwt-analyzer --version
jwt-analyzer --help
```

If the command is not found, activate the virtual environment again or run it through the active Python environment.

## Troubleshooting installation

| Symptom | What to check |
|---|---|
| `python` is not found on Windows | Try `py`; verify the Python launcher is installed. |
| Import errors after installing | Confirm the virtual environment is active and install from the repository root. |
| Dependency conflicts | Create a clean virtual environment and reinstall. |
| PowerShell token file has a BOM | Current file-reading helpers use UTF-8 with BOM handling; still keep token files to the compact JWT only. |
| Optional API dependencies missing | Install `.[service]` into the same active environment. |

## Release status and package safety

The repository documents `2.0.0.dev0` as unreleased development work. Do not assume a similarly named package on a package index represents the checkout you reviewed. Pin the version and source you intentionally test, verify release notes, and keep stable production deployments on the supported stable line until maintainers announce a v2 release.

---

**Back:** [Getting Started](Getting-Started) · **Next:** [CLI Reference](CLI-Reference)