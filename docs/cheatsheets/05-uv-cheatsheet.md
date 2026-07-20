# uv Cheat Sheet

> A practical reference for using **uv**, the fast Python package and project manager from Astral.

---

# Table of Contents

1. What is uv?
2. Why uv?
3. Installation
4. Verify Installation
5. Updating uv
6. Project Initialization
7. Virtual Environments
8. Python Version Management
9. Managing Dependencies
10. Development Dependencies
11. Running Commands
12. Scripts
13. Lock Files
14. Synchronizing Dependencies
15. Building Packages
16. Publishing Packages
17. Tool Installation
18. Workspaces
19. Project Structure
20. Common Commands
21. Best Practices
22. Common Errors

---

# What is uv?

**uv** is an all-in-one Python tool developed by **Astral**.

It combines the functionality of several tools into a single CLI.

Instead of using:

- pip
- virtualenv
- pyenv
- pip-tools
- pipx
- poetry (many workflows)

you can use **uv**.

---

# Why Use uv?

Benefits:

- Extremely fast
- Automatic virtual environments
- Dependency locking
- Python version management
- Package installation
- Tool installation
- Reproducible environments
- Cross-platform
- Modern workflow

---

# Installation

macOS

```bash
brew install uv
```

Official installer

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Windows

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

---

# Verify Installation

```bash
uv --version
```

---

# Update uv

Homebrew

```bash
brew upgrade uv
```

---

# Help

```bash
uv --help
```

Specific command

```bash
uv add --help
```

---

# Initialize a Project

```bash
uv init
```

Creates:

```
project/

├── .python-version
├── pyproject.toml
├── README.md
└── main.py
```

---

# Create Virtual Environment

```bash
uv venv
```

Creates

```
.venv/
```

---

# Activate Environment

macOS/Linux

```bash
source .venv/bin/activate
```

Windows

```powershell
.venv\Scripts\activate
```

---

# Use Without Activating

One of uv's biggest advantages:

```bash
uv run python main.py
```

No activation required.

---

# Python Version

Install latest

```bash
uv python install
```

Install specific version

```bash
uv python install 3.13
```

List installed

```bash
uv python list
```

Pin project version

```bash
uv python pin 3.13
```

Creates:

```
.python-version
```

---

# Install Package

```bash
uv add fastapi
```

Multiple packages

```bash
uv add fastapi sqlalchemy pydantic
```

Specific version

```bash
uv add "fastapi==0.116.1"
```

Version range

```bash
uv add "fastapi>=0.116,<0.117"
```

---

# Development Dependencies

```bash
uv add --dev pytest
```

Multiple

```bash
uv add --dev \
pytest \
ruff \
black \
mypy
```

---

# Remove Package

```bash
uv remove fastapi
```

---

# Upgrade Package

```bash
uv lock --upgrade-package fastapi
```

Upgrade everything

```bash
uv lock --upgrade
```

---

# Synchronize Environment

```bash
uv sync
```

Installs exactly what is specified in:

```
uv.lock
```

---

# Lock File

Generate

```bash
uv lock
```

Creates

```
uv.lock
```

Purpose:

- Reproducible builds
- Consistent versions
- Team collaboration

Commit this file to Git.

---

# Run Python

```bash
uv run python app.py
```

Module

```bash
uv run python -m app.main
```

---

# Run FastAPI

```bash
uv run uvicorn app.main:app --reload
```

---

# Run Pytest

```bash
uv run pytest
```

Coverage

```bash
uv run pytest --cov=app
```

---

# Run Ruff

```bash
uv run ruff check .
```

Fix issues

```bash
uv run ruff check . --fix
```

---

# Run Black

```bash
uv run black .
```

---

# Run MyPy

```bash
uv run mypy .
```

---

# Install CLI Tools

Example

```bash
uv tool install ruff
```

Another example

```bash
uv tool install httpie
```

List tools

```bash
uv tool list
```

Upgrade

```bash
uv tool upgrade ruff
```

Remove

```bash
uv tool uninstall ruff
```

---

# Temporary Commands

Run without installing

```bash
uvx ruff check .
```

Equivalent

```bash
uv tool run ruff check .
```

Useful for trying tools quickly.

---

# Building Packages

```bash
uv build
```

Creates

```
dist/

package.whl

package.tar.gz
```

---

# Publish

```bash
uv publish
```

Usually to PyPI.

---

# Dependency Tree

```bash
uv tree
```

Example

```
FastAPI

├── Starlette

├── Pydantic

└── AnyIO
```

---

# Project Structure

```
project/

├── .venv/
├── .python-version
├── pyproject.toml
├── uv.lock
├── README.md
├── app/
└── tests/
```

---

# pyproject.toml

Runtime

```toml
dependencies = [
    "fastapi",
    "sqlalchemy"
]
```

Development

```toml
[dependency-groups]

dev = [
    "pytest",
    "ruff"
]
```

---

# Workspaces

Create monorepo

```bash
uv init
```

Example

```
workspace/

├── api/

├── worker/

├── shared/
```

Managed with a single lock file.

---

# Useful Commands

Initialize

```bash
uv init
```

Create environment

```bash
uv venv
```

Install dependency

```bash
uv add fastapi
```

Install dev dependency

```bash
uv add --dev pytest
```

Remove

```bash
uv remove fastapi
```

Run application

```bash
uv run python main.py
```

Synchronize

```bash
uv sync
```

Lock

```bash
uv lock
```

Tree

```bash
uv tree
```

Build

```bash
uv build
```

Publish

```bash
uv publish
```

---

# Typical FastAPI Workflow

```
uv init

      ↓

uv python pin 3.13

      ↓

uv venv

      ↓

uv add fastapi

      ↓

uv add sqlalchemy

      ↓

uv add --dev pytest

      ↓

uv run uvicorn app.main:app --reload
```

---

# AI Platform Workflow

```
uv init

↓

uv add openai

↓

uv add anthropic

↓

uv add langchain

↓

uv add langgraph

↓

uv add chromadb

↓

uv run python app.py
```

---

# uv vs pip

| uv | pip |
|----|-----|
| Extremely fast | Slower |
| Creates virtual environments | Separate tool needed |
| Manages Python versions | No |
| Lock files | Limited |
| Tool management | No |
| Project management | Limited |
| One CLI | Multiple tools |

---

# Best Practices

- Use one virtual environment per project.
- Commit `uv.lock` to version control.
- Do **not** commit `.venv/`.
- Pin the Python version with `.python-version`.
- Separate runtime and development dependencies.
- Use `uv run` instead of activating environments when possible.
- Keep dependencies up to date.
- Review dependency trees periodically.
- Use `uv sync` to recreate environments consistently.
- Store secrets in `.env`, not in `pyproject.toml`.

---

# Common Errors

### Command not found

```text
uv: command not found
```

Ensure uv is installed and available in your `PATH`.

---

### Wrong Python version

Pin the desired version:

```bash
uv python pin 3.13
```

---

### Dependency conflict

Update the lock file:

```bash
uv lock --upgrade
```

---

### Missing package

Synchronize the environment:

```bash
uv sync
```

---

### ImportError

Verify the package is installed:

```bash
uv tree
```

or

```bash
uv add package-name
```

---

# Enterprise Project Layout

```
project/

├── app/
├── tests/
├── docs/
├── scripts/
├── .env
├── .env.example
├── .gitignore
├── .python-version
├── pyproject.toml
├── uv.lock
├── README.md
└── Dockerfile
```

---

# Recommended Development Dependencies

```bash
uv add --dev \
pytest \
pytest-asyncio \
pytest-cov \
ruff \
black \
mypy \
pre-commit \
ipython
```

---

# Recommended Runtime Dependencies (FastAPI)

```bash
uv add \
fastapi \
uvicorn \
sqlalchemy \
alembic \
pydantic \
pydantic-settings \
python-dotenv \
httpx
```

---

# Recommended AI Dependencies

```bash
uv add \
openai \
anthropic \
langchain \
langgraph \
tiktoken \
instructor
```

---

# Remember

`uv` has six primary responsibilities:

1. Manage Python installations.
2. Create and manage virtual environments.
3. Install and remove project dependencies.
4. Lock dependencies for reproducible builds.
5. Run Python applications and development tools.
6. Build and publish Python packages.

For modern Python development, `uv` provides a unified workflow that replaces multiple traditional tools while remaining compatible with the Python ecosystem.