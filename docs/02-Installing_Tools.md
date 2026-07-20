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
pydantic \
python-dotenv \
httpx
```

---

## What each package does

| Package | Purpose |
|----------|---------|
| FastAPI | API framework |
| Uvicorn | ASGI web server |
| Pydantic | Data validation |
| python-dotenv | Loads .env files |
| HTTPX | Modern HTTP client |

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
pydantic \
pydantic-settings \
python-dotenv \
httpx \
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

Development tools:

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