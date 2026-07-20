# Creating Common Project Files

After creating your project with `uv`, create the following files:

```
my_project/
│
├── .env
├── .env.example
├── .gitignore
├── .python-version
├── .pre-commit-config.yaml
├── pyproject.toml
├── README.md
├── LICENSE
├── Makefile
├── docker-compose.yml        (optional)
├── Dockerfile               (optional)
├── .editorconfig
├── .vscode/
│   ├── settings.json
│   ├── extensions.json
│   └── launch.json
│
├── app/
├── tests/
└── scripts/
```

---

# .env

Never commit this file.

Example:

```dotenv
########################################
# Application
########################################

APP_NAME=AI Platform
APP_ENV=development
DEBUG=true
LOG_LEVEL=INFO

########################################
# API Keys
########################################

OPENAI_API_KEY=
ANTHROPIC_API_KEY=

########################################
# Database
########################################

DATABASE_URL=postgresql://postgres:password@localhost:5432/appdb

########################################
# JWT
########################################

JWT_SECRET_KEY=change_me
JWT_ALGORITHM=HS256

########################################
# Misc
########################################

TIMEZONE=UTC
```

---

# .env.example

Commit this file.

Never include secrets.

```dotenv
APP_NAME=
APP_ENV=
DEBUG=

OPENAI_API_KEY=
ANTHROPIC_API_KEY=

DATABASE_URL=

JWT_SECRET_KEY=

TIMEZONE=
```

Purpose:

Allows other developers to know which environment variables are required.

---

# .gitignore

```gitignore
##################################################
# Virtual Environment
##################################################

.venv/

##################################################
# Python
##################################################

__pycache__/
*.py[cod]
*$py.class

##################################################
# Distribution
##################################################

build/
dist/
*.egg-info/

##################################################
# Testing
##################################################

.pytest_cache/
.coverage
coverage.xml
htmlcov/

##################################################
# Type Checking
##################################################

.mypy_cache/
.pyre/
.pytype/

##################################################
# Ruff
##################################################

.ruff_cache/

##################################################
# IDE
##################################################

.vscode/
.idea/

##################################################
# macOS
##################################################

.DS_Store

##################################################
# Environment Variables
##################################################

.env

##################################################
# Jupyter
##################################################

.ipynb_checkpoints/

##################################################
# Logs
##################################################

*.log

##################################################
# Temporary
##################################################

tmp/
temp/

##################################################
# Docker
##################################################

docker-data/

##################################################
# Terraform
##################################################

.terraform/
terraform.tfstate*
```

---

# .python-version

Example

```
3.13
```

This tells `uv` which Python version the project uses.

---

# .editorconfig

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
indent_style = space
indent_size = 4
insert_final_newline = true
trim_trailing_whitespace = true

[*.md]
trim_trailing_whitespace = false
```

Purpose:

Ensures every developer uses the same formatting.

---

# .pre-commit-config.yaml

```yaml
repos:

- repo: https://github.com/astral-sh/ruff-pre-commit
  rev: v0.12.0
  hooks:
    - id: ruff-check
    - id: ruff-format

- repo: https://github.com/pre-commit/pre-commit-hooks
  rev: v5.0.0
  hooks:
    - id: end-of-file-fixer
    - id: trailing-whitespace
```

Install hooks:

```bash
pre-commit install
```

Now every Git commit automatically:

- formats code
- removes trailing whitespace
- runs Ruff
- catches common mistakes

---

# Makefile

A Makefile provides convenient shortcuts for common commands.

```make
.PHONY: install run test lint format typecheck clean

install:
	uv sync

run:
	uv run python -m app.main

test:
	uv run pytest

lint:
	uv run ruff check .

format:
	uv run ruff format .

typecheck:
	uv run mypy app

clean:
	find . -type d -name "__pycache__" -exec rm -rf {} +
	find . -name "*.pyc" -delete
	rm -rf .pytest_cache
	rm -rf .mypy_cache
	rm -rf .ruff_cache
```

Examples:

```bash
make run

make test

make lint

make format
```

---

# LICENSE

Most open-source projects use:

```
MIT License
```

or

```
Apache 2.0
```

---

# VS Code Settings

## .vscode/settings.json

```json
{
    "python.defaultInterpreterPath": ".venv/bin/python",
    "python.testing.pytestEnabled": true,
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
        "source.fixAll.ruff": "always"
    },
    "python.analysis.typeCheckingMode": "basic"
}
```

---

## .vscode/extensions.json

```json
{
    "recommendations": [
        "ms-python.python",
        "ms-python.vscode-pylance",
        "charliermarsh.ruff",
        "ms-azuretools.vscode-docker",
        "eamodio.gitlens"
    ]
}
```

---

## .vscode/launch.json

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Run FastAPI",
            "type": "python",
            "request": "launch",
            "module": "uvicorn",
            "args": [
                "app.main:app",
                "--reload"
            ]
        }
    ]
}
```

---

# Dockerfile

```dockerfile
FROM python:3.13-slim

WORKDIR /app

COPY . .

RUN pip install uv

RUN uv sync

CMD ["uv", "run", "python", "-m", "app.main"]
```

---

# docker-compose.yml

```yaml
version: "3.9"

services:

  app:
    build: .
    ports:
      - "8000:8000"
    env_file:
      - .env

  postgres:
    image: postgres:17
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
      POSTGRES_DB: appdb
    ports:
      - "5432:5432"
```

---

# scripts/

Useful scripts:

```
scripts/

bootstrap.sh
deploy.sh
seed_database.py
cleanup.sh
```

Keep automation scripts here.

---

# tests/

Recommended structure

```
tests/

conftest.py
test_api.py
test_models.py
test_services.py
```

---

# Final Enterprise Repository Structure

```
my_project/

├── app/
├── tests/
├── scripts/
├── .venv/
├── .env
├── .env.example
├── .gitignore
├── .python-version
├── .editorconfig
├── .pre-commit-config.yaml
├── pyproject.toml
├── uv.lock
├── README.md
├── LICENSE
├── Makefile
├── Dockerfile
├── docker-compose.yml
└── .vscode/
```