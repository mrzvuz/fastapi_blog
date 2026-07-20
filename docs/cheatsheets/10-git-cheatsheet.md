# GitHub Actions Cheat Sheet

> A practical reference for using **GitHub Actions** to automate testing, building, and deploying FastAPI and AI applications.

---

# Table of Contents

1. What is GitHub Actions?
2. Key Concepts
3. Workflow Structure
4. Workflow Events
5. Jobs
6. Steps
7. Runners
8. Actions
9. Environment Variables
10. Secrets
11. Matrix Builds
12. Caching
13. Artifacts
14. Python + uv
15. FastAPI Testing
16. Docker Builds
17. Deployments
18. Reusable Workflows
19. Best Practices
20. Common Errors
21. Useful Examples

---

# What is GitHub Actions?

GitHub Actions is GitHub's built-in **CI/CD (Continuous Integration / Continuous Deployment)** platform.

It automatically runs workflows whenever specific events occur in your repository.

Examples:

- Run tests on every push
- Lint code
- Build Docker images
- Publish releases
- Deploy applications
- Run scheduled jobs

---

# CI/CD Pipeline

```
Developer

      │

git push

      │

GitHub Repository

      │

GitHub Actions

      │

Run Tests

      │

Build Docker Image

      │

Deploy
```

---

# Workflow Location

All workflows live in:

```
.github/

└── workflows/

    ci.yml
```

---

# Basic Workflow

```yaml
name: CI

on:
  push:

jobs:

  test:

    runs-on: ubuntu-latest

    steps:

      - uses: actions/checkout@v4

      - run: echo "Hello World"
```

---

# Workflow Anatomy

```
Workflow

    ↓

Trigger

    ↓

Job

    ↓

Step

    ↓

Action / Command
```

---

# Common Triggers

Push

```yaml
on:
  push:
```

Pull Request

```yaml
on:
  pull_request:
```

Manual

```yaml
on:
  workflow_dispatch:
```

Schedule

```yaml
on:
  schedule:
```

Multiple

```yaml
on:

  push:

  pull_request:
```

---

# Jobs

```yaml
jobs:

  test:

  build:

  deploy:
```

Jobs run in parallel by default.

Dependencies

```yaml
needs: test
```

---

# Steps

```yaml
steps:

  - uses: actions/checkout@v4

  - run: python --version

  - run: pytest
```

---

# Runners

GitHub-hosted

```yaml
runs-on: ubuntu-latest
```

Other options

```
ubuntu-latest

windows-latest

macos-latest
```

Self-hosted

```yaml
runs-on: self-hosted
```

---

# Actions

Checkout repository

```yaml
uses: actions/checkout@v4
```

Setup Python

```yaml
uses: actions/setup-python@v5

with:

  python-version: "3.13"
```

---

# Using uv

Install uv

```yaml
- uses: astral-sh/setup-uv@v5
```

Install dependencies

```yaml
- run: uv sync
```

Run application

```yaml
- run: uv run python app.py
```

---

# Environment Variables

```yaml
env:

  DEBUG: true
```

Step level

```yaml
- run: echo $DEBUG
```

---

# Secrets

GitHub

```
Repository

↓

Settings

↓

Secrets and variables

↓

Actions
```

Access

```yaml
env:

  OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
```

Never hardcode secrets in workflows.

---

# Expressions

```yaml
${{ github.actor }}

${{ github.ref }}

${{ github.sha }}

${{ github.repository }}
```

---

# Conditional Execution

```yaml
if: github.ref == 'refs/heads/main'
```

---

# Matrix Builds

```yaml
strategy:

  matrix:

    python-version:

      - "3.12"

      - "3.13"
```

Use

```yaml
python-version:

${{ matrix.python-version }}
```

---

# Caching Dependencies

```yaml
- uses: actions/cache@v4

  with:

    path: ~/.cache/uv

    key: uv-${{ hashFiles('uv.lock') }}
```

Benefits

- Faster workflows
- Reduced downloads

---

# Upload Artifacts

```yaml
- uses: actions/upload-artifact@v4

  with:

    name: coverage

    path: htmlcov/
```

Download later from the workflow page.

---

# Python Workflow

```yaml
steps:

- uses: actions/checkout@v4

- uses: actions/setup-python@v5

  with:

    python-version: "3.13"

- uses: astral-sh/setup-uv@v5

- run: uv sync

- run: uv run pytest
```

---

# Linting

```yaml
- run: uv run ruff check .

- run: uv run black --check .

- run: uv run mypy .
```

---

# Testing

```yaml
- run: uv run pytest
```

Coverage

```yaml
- run:

    uv run pytest

    --cov=app
```

---

# Build Docker Image

```yaml
- run:

    docker build

    -t fastapi-blog .
```

---

# Login to Docker Hub

```yaml
- uses: docker/login-action@v3
```

---

# Build & Push Image

```yaml
- uses:

    docker/build-push-action@v6
```

---

# Deploy Example

```
Run Tests

↓

Build Image

↓

Push Image

↓

Deploy
```

---

# Reusable Workflows

Call another workflow

```yaml
uses:

organization/repository

/.github/workflows/build.yml
```

Useful for enterprise projects.

---

# Workflow Example

```
Push

↓

Checkout

↓

Setup Python

↓

Install uv

↓

Install Dependencies

↓

Lint

↓

Test

↓

Build Docker

↓

Deploy
```

---

# Typical FastAPI Pipeline

```
Developer

↓

Push

↓

GitHub Actions

↓

uv sync

↓

ruff

↓

black

↓

mypy

↓

pytest

↓

Docker Build

↓

Deploy
```

---

# Common GitHub Context

```
github.actor

github.event

github.ref

github.sha

github.repository
```

---

# Common Errors

## Workflow not running

Wrong location

```
.github/workflows/
```

---

## YAML indentation

Incorrect

```yaml
jobs:
test:
```

Correct

```yaml
jobs:

  test:
```

---

## Missing secret

```
Secret not found
```

Create under

```
Settings

↓

Secrets
```

---

## Python version mismatch

```yaml
actions/setup-python
```

Must match your project version.

---

## Missing checkout

Always start with

```yaml
actions/checkout
```

---

# Useful Commands

Validate workflow locally (optional)

```bash
act
```

View workflow logs

```
GitHub

↓

Actions

↓

Select Workflow
```

---

# Common Official Actions

| Action | Purpose |
|---------|----------|
| actions/checkout | Clone repository |
| actions/setup-python | Install Python |
| astral-sh/setup-uv | Install uv |
| actions/cache | Cache dependencies |
| actions/upload-artifact | Upload files |
| docker/login-action | Docker login |
| docker/build-push-action | Build and push Docker images |

---

# Best Practices

- Keep workflows small and focused.
- Cache dependencies for faster builds.
- Use repository secrets for credentials.
- Pin action versions (e.g., `@v5`).
- Separate CI and CD workflows when appropriate.
- Run linting before tests.
- Run tests before building Docker images.
- Upload coverage reports as artifacts.
- Use matrix builds to test multiple Python versions.
- Fail fast to save CI time.

---

# GitHub Actions vs Jenkins

| GitHub Actions | Jenkins |
|----------------|----------|
| Built into GitHub | Separate server |
| YAML workflows | Groovy pipelines |
| GitHub-hosted runners | Self-managed agents |
| Easy setup | More maintenance |
| Excellent for GitHub repos | Flexible for many SCMs |

---

# Enterprise FastAPI CI/CD

```
Developer

      │

git push

      ▼

GitHub Actions

      │

Checkout

      ▼

Setup Python + uv

      ▼

Install Dependencies

      ▼

Ruff

      ▼

Black

      ▼

MyPy

      ▼

Pytest

      ▼

Build Docker Image

      ▼

Push to Registry

      ▼

Deploy to Production
```

---

# Remember

GitHub Actions has five primary responsibilities:

1. Automate repetitive development tasks.
2. Validate code quality with linting and testing.
3. Build and package applications.
4. Deploy applications consistently.
5. Integrate seamlessly with GitHub repositories.

For FastAPI and AI Platform projects, GitHub Actions serves as the automation engine that connects your source code to testing, containerization, and deployment.