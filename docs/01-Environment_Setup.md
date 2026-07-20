# Python Virtual Environments with `uv`

A complete beginner-to-advanced guide for setting up Python virtual environments using the **uv** package manager.

---

# Table of Contents

1. What is `uv`?
2. Install `uv`
3. Verify Installation
4. Create a Project
5. Initialize a Python Project
6. Install Python
7. Create a Virtual Environment
8. Activate the Virtual Environment
9. Install Packages
10. Remove Packages
11. Update Packages
12. Synchronize Dependencies
13. Running Python Applications
14. Project Structure
15. `.gitignore`
16. Daily Workflow
17. Best Practices
18. `uv` vs Traditional Python Workflow

---

# What is `uv`?

`uv` is an extremely fast Python package and project manager written in Rust by Astral.

It combines functionality traditionally provided by multiple tools:

- `pip`
- `venv`
- `virtualenv`
- `pip-tools`
- `pipx` (many use cases)
- Partial Python version management

Instead of using several tools, modern Python development can be done almost entirely with `uv`.

---

# Step 1 — Install `uv`

## macOS (Homebrew)

```bash
brew install uv
```

Or install directly from Astral:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

---

# Step 2 — Verify Installation

```bash
uv --version
```

Example:

```text
uv 0.9.x
```

---

# Step 3 — Create a Project

```bash
mkdir my_project
cd my_project
```

Current directory:

```
my_project/
```

---

# Step 4 — Initialize a Python Project

```bash
uv init
```

This creates a new Python project.

Project structure:

```
my_project/
├── .python-version
├── pyproject.toml
├── README.md
└── main.py
```

---

## `.python-version`

Example:

```text
3.13
```

Purpose:

Specifies which Python version this project should use.

---

## `pyproject.toml`

The central configuration file for modern Python projects.

Example:

```toml
[project]
name = "my-project"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = []
```

This replaces many older files such as:

- requirements.txt
- setup.py
- setup.cfg
- Pipfile

---

## `README.md`

Project documentation.

---

## `main.py`

Starter Python application.

---

# Step 5 — Install Python (Optional)

If Python isn't already installed:

```bash
uv python install 3.13
```

This command:

- Downloads Python
- Installs it
- Stores it inside uv's managed directory

Typically:

```
~/.local/share/uv/python/
```

List installed versions:

```bash
uv python list
```

Example:

```
3.11
3.12
3.13
```

---

# Step 6 — Create a Virtual Environment

```bash
uv venv
```

Creates:

```
.venv/
```

Project now becomes:

```
my_project/
├── .venv/
├── pyproject.toml
├── README.md
├── main.py
└── .python-version
```

---

## What's inside `.venv`?

```
.venv/

├── bin/
├── include/
├── lib/
└── pyvenv.cfg
```

### `bin/`

Contains executables:

```
python
pip
activate
activate.fish
activate.csh
```

---

### `lib/`

Contains installed packages.

Example:

```
site-packages/
```

Every package installed with `uv add` is stored here.

---

### `pyvenv.cfg`

Contains metadata about the virtual environment.

Example:

```text
home=/Users/username/.local/share/uv/python/3.13
```

---

# Step 7 — Activate the Virtual Environment

macOS/Linux:

```bash
source .venv/bin/activate
```

Terminal changes to:

```text
(.venv)
```

Now:

```bash
python
```

actually points to:

```
.venv/bin/python
```

instead of the system Python.

Deactivate:

```bash
deactivate
```

---

## Do You Always Need Activation?

No.

One of `uv`'s biggest advantages is that activation is often unnecessary.

Example:

```bash
uv run python main.py
```

or

```bash
uv run pytest
```

`uv` automatically uses the project's virtual environment.

---

# Step 8 — Install Packages

Install a package:

```bash
uv add requests
```

Equivalent to:

```bash
pip install requests
```

This automatically:

- Installs the package
- Updates `pyproject.toml`
- Creates or updates `uv.lock`

Example:

```toml
dependencies = [
    "requests>=2.32.0"
]
```

---

## Install Multiple Packages

```bash
uv add fastapi pydantic openai
```

---

## Install Development Dependencies

```bash
uv add --dev pytest black ruff mypy
```

Development dependencies are kept separate from runtime dependencies.

---

# Step 9 — Remove Packages

```bash
uv remove requests
```

Automatically updates:

- `pyproject.toml`
- `uv.lock`

---

# Step 10 — Update Packages

Update dependency lockfile:

```bash
uv lock --upgrade
```

Or update a specific package:

```bash
uv add requests@latest
```

---

# Step 11 — Synchronize Dependencies

When another developer clones your repository:

```bash
uv sync
```

`uv` reads:

- `pyproject.toml`
- `uv.lock`

and installs the exact dependency versions.

Similar to:

```bash
npm install
```

---

# Step 12 — Running Python Applications

Instead of:

```bash
python main.py
```

Use:

```bash
uv run python main.py
```

Or simply:

```bash
uv run main.py
```

Run a module:

```bash
uv run -m app.main
```

Run tests:

```bash
uv run pytest
```

Run Ruff:

```bash
uv run ruff check .
```

---

# Project Structure

Typical enterprise project:

```
my_project/

├── .venv/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── api/
│   ├── models/
│   ├── services/
│   └── utils/
│
├── tests/
│
├── pyproject.toml
├── uv.lock
├── .python-version
├── README.md
├── .gitignore
└── .env
```

---

# Recommended `.gitignore`

```gitignore
# Virtual Environment
.venv/

# Python
__pycache__/
*.pyc

# Testing
.pytest_cache/

# Type Checking
.mypy_cache/

# Ruff
.ruff_cache/

# Coverage
.coverage

# Environment Variables
.env

# macOS
.DS_Store
```

Do **NOT** ignore:

```
pyproject.toml
uv.lock
```

These should always be committed to Git.

---

# Daily Workflow

Create a project:

```bash
mkdir my_project
cd my_project
```

Initialize project:

```bash
uv init
```

Install Python (if necessary):

```bash
uv python install 3.13
```

Create virtual environment:

```bash
uv venv
```

(Optional) Activate it:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
uv add fastapi pydantic
```

Install development tools:

```bash
uv add --dev pytest ruff mypy
```

Run the application:

```bash
uv run python main.py
```

Run tests:

```bash
uv run pytest
```

Run Ruff:

```bash
uv run ruff check .
```

Update dependency lockfile:

```bash
uv lock
```

Synchronize dependencies:

```bash
uv sync
```

---

# Best Practices

## ✅ Keep one virtual environment per project

Store it inside:

```
.venv/
```

---

## ✅ Commit

Always commit:

```
pyproject.toml
uv.lock
```

These ensure every developer installs identical dependencies.

---

## ❌ Don't Commit

Never commit:

```
.venv/
```

Each developer should generate it locally.

---

## ✅ Prefer `uv add`

Instead of manually editing:

```toml
dependencies = [...]
```

use:

```bash
uv add package_name
```

---

## ✅ Use `uv run`

Instead of activating the environment every time:

```bash
uv run python main.py
```

---

## ✅ Separate Runtime and Development Dependencies

Runtime:

```bash
uv add fastapi
```

Development:

```bash
uv add --dev pytest ruff black mypy
```

---

## ✅ Recreate Broken Environments

If `.venv` becomes corrupted:

```bash
rm -rf .venv
uv sync
```

This recreates everything from the lockfile.

---

# `uv` vs Traditional Python Workflow

| Task | Traditional | `uv` |
|------|-------------|------|
| Create virtual environment | `python -m venv .venv` | `uv venv` |
| Activate environment | `source .venv/bin/activate` | Optional |
| Install package | `pip install requests` | `uv add requests` |
| Install dependencies | `pip install -r requirements.txt` | `uv sync` |
| Update dependency list | `pip freeze` | Automatic |
| Run application | `python app.py` | `uv run python app.py` |
| Run tests | `pytest` | `uv run pytest` |
| Lock dependencies | `pip-tools` | Automatic (`uv.lock`) |

---

# Summary

Modern Python projects using `uv` typically include these key files:

| File | Purpose |
|------|---------|
| `.venv/` | Local virtual environment (not committed) |
| `.python-version` | Preferred Python version |
| `pyproject.toml` | Project metadata and dependencies |
| `uv.lock` | Exact locked dependency versions |
| `.gitignore` | Files ignored by Git |
| `README.md` | Project documentation |
| `.env` | Environment variables (not committed) |

With `uv`, Python development becomes simpler, faster, and more reproducible. For most modern projects, the core workflow is:

```bash
uv init
uv python install 3.13
uv venv
uv add <package>
uv run python main.py
uv sync
```