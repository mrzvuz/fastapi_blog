# FastAPI Cheat Sheet

> A quick reference for building modern Python APIs with FastAPI.

---

# Table of Contents

1. Installation
2. Project Structure
3. Creating an App
4. Running the Server
5. Path Operations
6. Path Parameters
7. Query Parameters
8. Request Body
9. Response Models
10. Status Codes
11. Dependency Injection
12. Routers
13. Templates (Jinja2)
14. Static Files
15. Forms
16. File Uploads
17. Cookies
18. Headers
19. Authentication
20. SQLAlchemy
21. Async
22. Background Tasks
23. Middleware
24. Error Handling
25. Environment Variables
26. Testing
27. Useful Commands

---

# Installation

```bash
uv init

uv venv

source .venv/bin/activate

uv add fastapi

uv add uvicorn

uv add jinja2

uv add python-multipart

uv add sqlalchemy

uv add alembic

uv add psycopg[binary]
```

Run:

```bash
uv run uvicorn app.main:app --reload
```

---

# Create an App

```python
from fastapi import FastAPI

app = FastAPI()
```

---

# Hello World

```python
@app.get("/")
def home():
    return {"message": "Hello World"}
```

---

# Run Server

```bash
uv run uvicorn app.main:app --reload
```

Options

```
--reload
--host 0.0.0.0
--port 8000
```

---

# HTTP Methods

```python
@app.get()

@app.post()

@app.put()

@app.patch()

@app.delete()

@app.options()

@app.head()
```

---

# Path Parameters

```python
@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"id": user_id}
```

---

# Query Parameters

```
GET /users?page=2&limit=20
```

```python
@app.get("/users")
def users(page: int = 1, limit: int = 20): ...
```

---

# Multiple Query Parameters

```python
@app.get("/posts")
def posts(page: int = 1, search: str | None = None, published: bool = True): ...
```

---

# Request Body

```python
from pydantic import BaseModel


class User(BaseModel):
    username: str
    email: str


@app.post("/users")
def create_user(user: User):
    return user
```

---

# Response Model

```python
@app.get("/users/{id}", response_model=User)
def get_user(id: int): ...
```

---

# Status Codes

```python
from fastapi import status

@app.post(
    "/users",
    status_code=status.HTTP_201_CREATED
)
```

Common

```
200 OK

201 CREATED

204 NO CONTENT

400 BAD REQUEST

401 UNAUTHORIZED

403 FORBIDDEN

404 NOT FOUND

422 VALIDATION ERROR

500 INTERNAL SERVER ERROR
```

---

# Path Operation Metadata

```python
@app.get(
    "/users",
    tags=["Users"],
    summary="Get users",
    description="Returns all users"
)
```

---

# Path Parameters Validation

```python
from fastapi import Path


@app.get("/users/{id}")
def user(id: int = Path(gt=0)): ...
```

---

# Query Validation

```python
from fastapi import Query


@app.get("/search")
def search(q: str = Query(min_length=3, max_length=30)): ...
```

---

# Dependency Injection

```python
from fastapi import Depends


def get_db(): ...


@app.get("/")
def home(db=Depends(get_db)): ...
```

---

# APIRouter

```python
from fastapi import APIRouter

router = APIRouter()


@router.get("/")
def users(): ...
```

Register

```python
app.include_router(router)
```

---

# Jinja2 Templates

```python
from fastapi.templating import Jinja2Templates

templates = Jinja2Templates(directory="templates")
```

```python
return templates.TemplateResponse("home.html", {"request": request, "posts": posts})
```

---

# Template Inheritance

layout.html

```jinja
{% block content %}
{% endblock %}
```

home.html

```jinja
{% extends "layout.html" %}

{% block content %}

...

{% endblock %}
```

---

# Static Files

```python
from fastapi.staticfiles import StaticFiles

app.mount("/static", StaticFiles(directory="static"), name="static")
```

---

# Forms

```python
from fastapi import Form


@app.post("/login")
def login(username: str = Form(), password: str = Form()): ...
```

Requires

```bash
uv add python-multipart
```

---

# File Upload

```python
from fastapi import UploadFile


@app.post("/upload")
async def upload(file: UploadFile): ...
```

---

# Cookies

```python
from fastapi import Response

response.set_cookie(key="theme", value="dark")
```

Read cookie

```python
from fastapi import Cookie

theme: str = Cookie()
```

---

# Headers

```python
from fastapi import Header

user_agent: str = Header()
```

---

# Redirect

```python
from fastapi.responses import RedirectResponse

return RedirectResponse("/")
```

---

# HTML Response

```python
from fastapi.responses import HTMLResponse

@app.get(
    response_class=HTMLResponse
)
```

---

# JSON Response

```python
from fastapi.responses import JSONResponse

return JSONResponse(status_code=201, content={"ok": True})
```

---

# Authentication

Typical stack

```
JWT

OAuth2

Bearer Token

Password Hashing

Current User Dependency
```

Useful packages

```
passlib

pyjwt

python-jose
```

---

# SQLAlchemy

```python
engine

Session

Base

relationship()

select()

commit()

refresh()

rollback()
```

---

# Async

```python
@app.get("/")
async def home(): ...
```

Await

```python
await some_function()
```

---

# Background Tasks

```python
from fastapi import BackgroundTasks


@app.post("/")
def create(background_tasks: BackgroundTasks): ...
```

---

# Middleware

```python
@app.middleware("http")
async def middleware(request, call_next):
    response = await call_next(request)
    return response
```

---

# Exception

```python
from fastapi import HTTPException

raise HTTPException(status_code=404, detail="User not found")
```

---

# Custom Exception Handler

```python
@app.exception_handler(...)
```

---

# Environment Variables

```
.env
```

Load

```python
from dotenv import load_dotenv

load_dotenv()
```

or

```python
from pydantic_settings import BaseSettings
```

---

# Testing

```bash
uv add --dev pytest
```

```python
from fastapi.testclient import TestClient
```

---

# Automatic Documentation

Swagger

```
/docs
```

ReDoc

```
/redoc
```

OpenAPI JSON

```
/openapi.json
```

---

# Useful FastAPI Classes

```
FastAPI

APIRouter

Depends

Request

Response

BackgroundTasks

UploadFile

File

Form

Cookie

Header

Query

Path

HTTPException

status

Jinja2Templates

StaticFiles
```

---

# Useful Pydantic Classes

```
BaseModel

Field

EmailStr

HttpUrl

BaseSettings
```

---

# Project Structure

```
app/

├── main.py
├── config.py
├── database.py
├── dependencies.py
├── models.py
├── schemas.py
├── routers/
├── services/
├── templates/
├── static/
└── utils/
```

---

# Useful uv Commands

```bash
uv init

uv venv

source .venv/bin/activate

uv add fastapi

uv add sqlalchemy

uv sync

uv lock

uv run uvicorn app.main:app --reload

uv run pytest

uv run ruff check .

uv run ruff format .
```

---

# Useful HTTP Status Codes

| Code | Meaning |
|------|----------|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Validation Error |
| 500 | Internal Server Error |

---

# FastAPI Request Lifecycle

```
Client

↓

Router

↓

Dependency Injection

↓

Validation (Pydantic)

↓

Business Logic

↓

Database

↓

Response Model

↓

JSON / HTML Response
```

---

# Best Practices

- Keep routes thin.
- Put business logic in service classes/functions.
- Validate everything with Pydantic.
- Use dependency injection.
- Use APIRouter for modular applications.
- Store secrets in `.env`.
- Use Alembic for migrations.
- Prefer async for I/O-bound work.
- Write tests for APIs.
- Use type hints everywhere.
- Keep configuration centralized.
- Use structured logging.
- Follow RESTful API conventions.
- Use Ruff for linting and formatting.
- Document endpoints with OpenAPI.