# FDE / AI Platform Engineer Development Environment

A typical Forward Deployed Engineer works on:

- APIs
- AI/LLMs
- Backend services
- Data processing
- Testing
- Code quality
- Containers
- Cloud deployments
- Automation
- Databases

The following packages form an excellent starting point for almost every project.

---

# Core Development Tools

Install development tools:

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

These are development dependencies and are not included when deploying production applications.

---

## What each tool does

| Tool | Purpose |
|-------|---------|
| pytest | Unit testing framework |
| pytest-asyncio | Test async FastAPI applications |
| pytest-cov | Code coverage reports |
| ruff | Extremely fast linter and formatter |
| black | Opinionated code formatter |
| mypy | Static type checker |
| pre-commit | Runs checks before every Git commit |
| ipython | Interactive Python REPL |

---

# Backend API Packages

For modern backend development:

```bash
uv add \
fastapi \
uvicorn \
jinja2 \
python-multipart \
pydantic \
pydantic-settings \
python-dotenv \
httpx \
email-validator
```

---

## What each package does

| Package | Purpose |
|----------|---------|
| FastAPI | Modern, high-performance Python web framework for building APIs and web applications. |
| Uvicorn | ASGI server used to run FastAPI applications. |
| Jinja2 | Server-side HTML template engine used to render dynamic web pages. |
| python-multipart | Parses HTML form data and enables file uploads (`multipart/form-data`). Required for forms and file uploads in FastAPI. |
| Pydantic | Data validation, parsing, and serialization using Python type hints. |
| Pydantic Settings | Loads application configuration from environment variables and `.env` files. |
| python-dotenv | Reads environment variables from a `.env` file during local development. |
| HTTPX | Modern synchronous and asynchronous HTTP client for calling external APIs. |
| email-validator | Validates email addresses. Used by Pydantic's `EmailStr` type. |

---

## Why Jinja2?

Jinja2 is FastAPI's recommended template engine for server-side rendered HTML.

Typical usage:

```python
from fastapi.templating import Jinja2Templates

templates = Jinja2Templates(directory="templates")
```

It allows you to:

- Render HTML pages
- Pass variables from Python to HTML
- Use loops and conditionals inside templates
- Create reusable layouts
- Build traditional web applications alongside REST APIs

Example:

```python
return templates.TemplateResponse(
    "index.html",
    {
        "request": request,
        "posts": posts,
    },
)
```

---

## Why python-multipart?

FastAPI requires `python-multipart` whenever your application accepts:

- HTML forms
- Login forms
- Registration forms
- File uploads
- Image uploads

Without it, you'll receive an error similar to:

```
RuntimeError:
Form data requires "python-multipart" to be installed.
```

Example:

```python
from fastapi import UploadFile, File


async def upload_image(image: UploadFile = File(...)): ...
```

---

## Why email-validator?

Pydantic uses this package whenever you use:

```python
from pydantic import EmailStr
```

Example:

```python
class UserCreate(BaseModel):
    email: EmailStr
```

Without installing `email-validator`, Pydantic cannot validate email addresses.

---

# AI / LLM Packages

Install:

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

## Explanation

| Package | Purpose |
|----------|---------|
| openai | OpenAI SDK |
| anthropic | Claude SDK |
| langchain | LLM orchestration |
| langgraph | Agent workflows |
| tiktoken | Token counting |
| instructor | Structured JSON outputs |

---

# Data Engineering Packages

```bash
uv add \
pandas \
numpy \
pyarrow \
orjson
```

---

## Explanation

| Package | Purpose |
|----------|---------|
| pandas | DataFrames |
| numpy | Numerical computing |
| pyarrow | Apache Arrow / Parquet |
| orjson | Extremely fast JSON serialization |

---

# Database Packages

```bash
uv add \
sqlalchemy \
alembic \
psycopg[binary]
```

---

## Explanation

| Package | Purpose |
|----------|---------|
| SQLAlchemy | ORM |
| Alembic | Database migrations |
| psycopg | PostgreSQL driver |

---

# Async Programming

```bash
uv add \
aiofiles \
aiosqlite
```

---

## Explanation

| Package | Purpose |
|----------|---------|
| aiofiles | Async file I/O |
| aiosqlite | Async SQLite driver |

---

# Observability

```bash
uv add \
loguru \
rich
```

---

## Explanation

| Package | Purpose |
|----------|---------|
| loguru | Better logging |
| rich | Beautiful terminal output |

---

# Configuration

```bash
uv add \
pydantic-settings
```

Used for:

- environment variables
- configuration management
- secrets

---

# Security

```bash
uv add \
cryptography \
pyjwt \
passlib[bcrypt]
```

---

## Explanation

| Package | Purpose |
|----------|---------|
| cryptography | Encryption |
| PyJWT | JWT authentication |
| passlib | Password hashing |

---

# Useful Utilities

```bash
uv add \
typer \
tenacity \
python-dateutil
```

---

## Explanation

| Package | Purpose |
|----------|---------|
| typer | Build CLIs |
| tenacity | Retry failed API calls |
| python-dateutil | Date parsing |

---

# Optional AI Packages

Depending on your project:

```bash
uv add \
faiss-cpu \
chromadb \
sentence-transformers
```

These are commonly used for:

- embeddings
- semantic search
- RAG applications
- vector databases

---

# Enterprise API Stack

For a typical enterprise FastAPI project, your `pyproject.toml` might include:

### Runtime Dependencies

- fastapi
- uvicorn
- pydantic
- pydantic-settings
- sqlalchemy
- alembic
- psycopg
- openai
- anthropic
- langchain
- langgraph
- httpx
- python-dotenv
- pandas
- numpy
- orjson
- loguru
- rich
- typer
- tenacity

### Development Dependencies

- pytest
- pytest-asyncio
- pytest-cov
- ruff
- black
- mypy
- pre-commit
- ipython

---

# Install Everything at Once

For a new project, you can bootstrap an excellent FDE development environment with:

```bash
uv add \
fastapi \
uvicorn \
jinja2 \
python-multipart \
pydantic \
pydantic-settings \
python-dotenv \
httpx \
email-validator \
openai \
anthropic \
langchain \
langgraph \
tiktoken \
instructor \
pandas \
numpy \
pyarrow \
orjson \
sqlalchemy \
alembic \
psycopg[binary] \
aiofiles \
aiosqlite \
loguru \
rich \
cryptography \
pyjwt \
passlib[bcrypt] \
typer \
tenacity \
python-dateutil
```