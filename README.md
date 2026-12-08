# Ironhack Statistical Test Navigator

Interactive guide for selecting and understanding statistical tests.

## Installation

This project uses [UV](https://docs.astral.sh/uv/) for Python version management, virtual environment creation, and dependency management.

Make sure UV is installed before proceeding. See the [UV installation guide](https://docs.astral.sh/uv/getting-started/installation/) for instructions.

From the project root directory, run:

```bash
uv python install
uv sync --locked
```

UV will install the Python version specified in `.python-version`, create the virtual environment, and install the dependencies recorded in `uv.lock`.

Manual activation of the virtual environment is not required.

## Run locally

```bash
uv run --locked mkdocs serve
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000).

## Build

```bash
uv run --locked mkdocs build --strict
```

The generated static website will be available in the `site/` directory.

Strict mode ensures that MkDocs warnings cause the build to fail.

## Project structure

```text
.
├── docs/
├── mkdocs.yml
├── .python-version
├── pyproject.toml
└── uv.lock
```

| File or directory | Description |
|---|---|
| `docs/` | Website content and documentation. |
| `mkdocs.yml` | MkDocs configuration. |
| `.python-version` | Python version used by the project. |
| `pyproject.toml` | Project metadata and dependency declarations. |
| `uv.lock` | Locked dependency versions for reproducible installations. |
