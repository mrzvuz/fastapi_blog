# Pytest Cheat Sheet

> A practical reference for using **Pytest** to test Python and FastAPI applications.

---

# Table of Contents

1. What is Pytest?
2. Installation
3. Project Structure
4. Running Tests
5. Test Discovery
6. Writing Your First Test
7. Assertions
8. Fixtures
9. Fixture Scopes
10. Parametrized Tests
11. Exception Testing
12. Mocking
13. Temporary Files
14. FastAPI TestClient
15. Testing APIs
16. Async Testing
17. Database Testing
18. Code Coverage
19. Skipping Tests
20. Markers
21. Useful Commands
22. Best Practices
23. Common Errors

---

# What is Pytest?

Pytest is Python's most popular testing framework.

It is used to test:

- Functions
- Classes
- APIs
- Databases
- FastAPI applications
- AI applications
- CLI applications

---

# Installation

```bash
uv add --dev \
pytest \
pytest-asyncio \
pytest-cov
```

---

# Typical Project Structure

```
project/

├── app/
│
├── tests/
│   ├── conftest.py
│   ├── test_users.py
│   ├── test_posts.py
│   └── test_auth.py
│
├── pyproject.toml
```

---

# Test Discovery

Pytest automatically discovers files named:

```
test_*.py

*_test.py
```

Functions

```python
def test_login():
```

Classes

```python
class TestUsers:
```

---

# Your First Test

```python
def add(a, b):
    return a + b
```

```python
def test_add():

    assert add(2, 3) == 5
```

Run

```bash
pytest
```

---

# Assertions

```python
assert x == y

assert x != y

assert x is None

assert x is not None

assert True

assert False

assert "admin" in users

assert isinstance(user, User)
```

---

# Setup with Fixtures

```python
import pytest


@pytest.fixture
def user():

    return {"name": "Adam"}
```

Use

```python
def test_user(user):

    assert user["name"] == "Adam"
```

---

# Fixture Scopes

```
function

class

module

package

session
```

Example

```python
@pytest.fixture(
    scope="session"
)
```

---

# Parametrized Tests

```python
import pytest


@pytest.mark.parametrize("a,b,result", [(1, 2, 3), (5, 5, 10), (10, 10, 20)])
def test_add(a, b, result):

    assert a + b == result
```

---

# Exception Testing

```python
import pytest

with pytest.raises(ValueError):
    int("abc")
```

---

# Skip Tests

```python
@pytest.mark.skip
```

Conditional

```python
@pytest.mark.skipif(
    sys.platform == "win32",
    reason="Linux only"
)
```

---

# Expected Failure

```python
@pytest.mark.xfail
```

---

# Markers

```python
@pytest.mark.slow

@pytest.mark.database

@pytest.mark.integration
```

Run

```bash
pytest -m slow
```

---

# Temporary Directory

```python
def test_file(tmp_path):

    file = tmp_path / "test.txt"

    file.write_text("Hello")

    assert file.read_text() == "Hello"
```

---

# Monkeypatch

```python
def test_env(monkeypatch):

    monkeypatch.setenv("DEBUG", "true")
```

---

# Mocking

```python
from unittest.mock import Mock

service = Mock()

service.send_email.return_value = True

assert service.send_email()
```

---

# FastAPI TestClient

```python
from fastapi.testclient import TestClient

from app.main import app

client = TestClient(app)
```

---

# Test GET Endpoint

```python
def test_home():

    response = client.get("/")

    assert response.status_code == 200
```

---

# Test POST Endpoint

```python
def test_create_user():

    response = client.post(
        "/users", json={"username": "adam", "email": "adam@test.com"}
    )

    assert response.status_code == 201
```

---

# Response JSON

```python
data = response.json()

assert data["username"] == "adam"
```

---

# Async Tests

```python
import pytest


@pytest.mark.asyncio
async def test_async():

    result = await get_user()

    assert result.id == 1
```

---

# HTTPX Async Client

```python
from httpx import AsyncClient
```

```python
async with AsyncClient(app=app, base_url="http://test") as client:
    response = await client.get("/")
```

---

# Database Fixture

```python
@pytest.fixture
def db():

    db = TestingSession()

    yield db

    db.close()
```

---

# Dependency Override (FastAPI)

```python
app.dependency_overrides[get_db] = override_db
```

---

# Cleanup

```python
yield db

db.close()
```

---

# Code Coverage

Run

```bash
pytest --cov
```

Coverage report

```bash
pytest --cov=app
```

HTML report

```bash
pytest --cov=app \
--cov-report=html
```

Open

```
htmlcov/index.html
```

---

# Verbose Mode

```bash
pytest -v
```

---

# Stop on First Failure

```bash
pytest -x
```

---

# Run One File

```bash
pytest tests/test_users.py
```

---

# Run One Test

```bash
pytest tests/test_users.py::test_create_user
```

---

# Show Print Statements

```bash
pytest -s
```

---

# Failed Tests

```bash
pytest --lf
```

---

# Parallel Testing

Install

```bash
uv add --dev pytest-xdist
```

Run

```bash
pytest -n auto
```

---

# Common Fixtures

```
tmp_path

monkeypatch

capsys

capfd

tmpdir
```

---

# conftest.py

Shared fixtures belong here.

```
tests/

conftest.py
```

Example

```python
@pytest.fixture
def client():

    return TestClient(app)
```

---

# Typical Testing Flow

```
HTTP Request

↓

TestClient

↓

FastAPI

↓

Database

↓

Response

↓

Assertions
```

---

# Common Errors

### Tests not found

Wrong filename

```
users.py

❌

test_users.py

✅
```

---

### Forgot assert

```python
assert response.status_code == 200
```

---

### Forgot fixture

```python
@pytest.fixture
```

---

### Forgot asyncio marker

```python
@pytest.mark.asyncio
```

---

### Database not cleaned

Always rollback or recreate the test database.

---

# Useful Commands

Run all tests

```bash
pytest
```

Verbose

```bash
pytest -v
```

Coverage

```bash
pytest --cov=app
```

HTML coverage

```bash
pytest --cov-report=html
```

Stop on first failure

```bash
pytest -x
```

Run last failed

```bash
pytest --lf
```

Run marker

```bash
pytest -m integration
```

---

# Best Practices

- Keep tests independent.
- Use fixtures instead of duplicated setup.
- One assertion focus per test.
- Use descriptive test names.
- Mock external APIs.
- Never test production databases.
- Keep unit tests fast.
- Separate unit, integration, and end-to-end tests.
- Measure code coverage.
- Test both success and failure scenarios.

---

# Test Pyramid

```
            UI Tests
               ▲
         Integration Tests
               ▲
           Unit Tests
```

Aim to have:

- Many unit tests
- Fewer integration tests
- Very few end-to-end tests

---

# Unit vs Integration Tests

| Unit Test | Integration Test |
|-----------|------------------|
| Tests one function | Tests multiple components |
| Very fast | Slower |
| Uses mocks | Uses real services or test databases |
| Easy to debug | More realistic |
| High isolation | Lower isolation |

---

# Useful Development Packages

```bash
uv add --dev \
pytest \
pytest-asyncio \
pytest-cov \
pytest-xdist \
httpx
```

---

# Remember

Pytest has five primary responsibilities:

1. Discover tests.
2. Execute tests.
3. Report failures clearly.
4. Support fixtures for reusable setup.
5. Measure confidence in your application through automated testing.

Well-tested FastAPI applications are easier to refactor, deploy, and maintain. Treat tests as part of your application—not as an afterthought.