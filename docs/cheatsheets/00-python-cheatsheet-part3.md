---

# Table of Contents (Part 3)

25. Standard Library Essentials
26. Virtual Environments (uv)
27. Testing Basics
28. Performance Tips
29. Python Idioms
30. Enterprise Project Structure
31. Logging
32. Time Complexity
33. PEP 8 Quick Reference
34. Useful One-Liners
35. Interview Quick Reference
36. Best Practices

---

# Standard Library Essentials

## pathlib

Modern file and directory handling.

```python
from pathlib import Path

path = Path("data.txt")

path.exists()

path.is_file()

path.is_dir()

path.read_text()

path.write_text("Hello")

path.mkdir(exist_ok=True)

path.unlink()
```

---

## os

Interact with the operating system.

```python
import os

os.getcwd()

os.chdir()

os.listdir()

os.environ

os.remove()

os.rename()
```

---

## sys

Python runtime information.

```python
import sys

sys.version

sys.platform

sys.argv

sys.path

sys.exit()
```

---

## datetime

Working with dates and times.

```python
from datetime import datetime

now = datetime.now()

today = now.date()

current_time = now.time()
```

Formatting:

```python
now.strftime("%Y-%m-%d")
```

Parsing:

```python
datetime.strptime("2026-07-20", "%Y-%m-%d")
```

---

## time

```python
import time

time.sleep(2)

time.time()
```

---

## uuid

Generate unique identifiers.

```python
import uuid

uuid.uuid4()
```

---

## hashlib

Hash data.

```python
import hashlib

hashlib.sha256(b"hello").hexdigest()
```

---

## json

Serialize and deserialize JSON.

```python
import json

json.dumps(data)

json.loads(text)

json.dump(data, file)

json.load(file)
```

---

## csv

```python
import csv

with open("users.csv") as file:
    reader = csv.reader(file)
```

---

## collections

Useful specialized containers.

```python
from collections import Counter

Counter("banana")
```

```python
from collections import defaultdict

d = defaultdict(list)
```

```python
from collections import deque

queue = deque()
```

---

## itertools

Efficient looping utilities.

```python
from itertools import count

count()
```

```python
from itertools import chain

chain(a, b)
```

```python
from itertools import combinations

combinations(items, 2)
```

---

## functools

Useful functional programming helpers.

```python
from functools import lru_cache


@lru_cache
def fib(n): ...
```

```python
from functools import partial
```

```python
from functools import reduce
```

---

## statistics

```python
import statistics

statistics.mean(data)

statistics.median(data)

statistics.stdev(data)
```

---

# Virtual Environments (uv)

Create project:

```bash
uv init
```

Create virtual environment:

```bash
uv venv
```

Activate (macOS/Linux):

```bash
source .venv/bin/activate
```

Install package:

```bash
uv add fastapi
```

Install development package:

```bash
uv add --dev pytest
```

Upgrade package:

```bash
uv add --upgrade fastapi
```

Sync dependencies:

```bash
uv sync
```

Run application:

```bash
uv run python main.py
```

Run without activating environment:

```bash
uv run pytest
```

---

# Testing Basics

Run all tests:

```bash
pytest
```

Run one file:

```bash
pytest test_users.py
```

Verbose:

```bash
pytest -v
```

Coverage:

```bash
pytest --cov
```

Specific test:

```bash
pytest test_api.py::test_login
```

---

# Performance Tips

Prefer:

```python
set
```

instead of

```python
list
```

for membership tests.

---

Use:

```python
dict.get()
```

instead of:

```python
if key in dict
```

---

Prefer generators:

```python
(x * x for x in numbers)
```

instead of:

```python
[x * x for x in numbers]
```

for large datasets.

---

Use:

```python
join()
```

instead of repeated string concatenation.

Good:

```python
" ".join(words)
```

Avoid:

```python
result += word
```

inside large loops.

---

Use comprehensions when appropriate:

```python
[x * x for x in range(10)]
```

---

# Python Idioms

Swap values:

```python
a, b = b, a
```

---

Multiple assignment:

```python
x, y, z = 1, 2, 3
```

---

Enumerate:

```python
for index, value in enumerate(items):
    ...
```

---

Zip:

```python
for name, age in zip(names, ages):
    ...
```

---

Dictionary iteration:

```python
for key, value in data.items():
    ...
```

---

Safe dictionary access:

```python
user.get("name")
```

---

Truthiness:

```python
if items:
    ...
```

instead of:

```python
if len(items) > 0:
    ...
```

---

Ternary operator:

```python
status = "Adult" if age >= 18 else "Minor"
```

---

Unpacking:

```python
first, *middle, last = values
```

---

# Enterprise Project Structure

```
project/

├── app/

│   ├── api/

│   ├── core/

│   ├── database/

│   ├── models/

│   ├── schemas/

│   ├── services/

│   ├── repositories/

│   ├── utils/

│   └── main.py

├── tests/

├── docs/

├── scripts/

├── .env

├── .gitignore

├── pyproject.toml

├── README.md

└── Dockerfile
```

---

# Logging

Basic:

```python
import logging

logging.basicConfig(level=logging.INFO)

logging.info("Application started")
```

Recommended:

```python
from loguru import logger

logger.info("Server started")

logger.error("Something failed")
```

---

# Time Complexity

## List

| Operation | Complexity |
|------------|------------|
| Index | O(1) |
| Append | O(1) |
| Pop End | O(1) |
| Insert Front | O(n) |
| Search | O(n) |

---

## Dictionary

| Operation | Complexity |
|------------|------------|
| Get | O(1) |
| Insert | O(1) |
| Delete | O(1) |
| Search Key | O(1) |

---

## Set

| Operation | Complexity |
|------------|------------|
| Add | O(1) |
| Remove | O(1) |
| Membership | O(1) |

---

# PEP 8 Quick Reference

Variables:

```python
snake_case
```

Classes:

```python
PascalCase
```

Constants:

```python
UPPER_CASE
```

Private:

```python
_private
```

Indentation:

```text
4 spaces
```

Line length:

```text
88 characters (Black default)
```

Imports:

```python
# Standard library

# Third-party

# Local imports
```

---

# Useful One-Liners

Reverse string:

```python
text[::-1]
```

Flatten list:

```python
[item for row in matrix for item in row]
```

Remove duplicates:

```python
list(set(items))
```

Dictionary merge:

```python
a | b
```

Sort:

```python
sorted(items)
```

Unique values:

```python
set(items)
```

Transpose matrix:

```python
list(zip(*matrix))
```

Count frequency:

```python
from collections import Counter

Counter(items)
```

---

# Interview Quick Reference

Know these topics well:

- Mutable vs Immutable
- List vs Tuple
- List vs Set
- Dictionary Internals
- == vs is
- *args vs **kwargs
- LEGB Scope
- Closures
- Decorators
- Context Managers
- Generators
- Iterators
- Type Hinting
- Dataclasses
- Async Programming
- GIL (Global Interpreter Lock)
- Multiprocessing vs Threading
- Packages vs Modules
- Virtual Environments
- Dependency Management
- PEP 8
- Time Complexity

---

# Best Practices

## Project Organization

- One virtual environment per project.
- Use `uv` for dependency management.
- Keep secrets in `.env`.
- Never commit credentials.

---

## Code Quality

- Follow PEP 8.
- Use Ruff for linting.
- Use Black for formatting.
- Use MyPy for static type checking.
- Write docstrings for public APIs.
- Keep functions small and focused.

---

## Testing

- Write unit tests.
- Test edge cases.
- Use fixtures.
- Mock external APIs.
- Measure coverage.

---

## Performance

- Choose the appropriate data structure.
- Avoid unnecessary nested loops.
- Use generators for streaming data.
- Cache expensive computations.
- Profile before optimizing.

---

## Security

- Validate all user input.
- Never hard-code secrets.
- Use parameterized SQL queries.
- Escape untrusted HTML.
- Keep dependencies updated.

---

## APIs

- Return proper HTTP status codes.
- Validate request data.
- Use Pydantic models.
- Document APIs with OpenAPI.
- Handle exceptions gracefully.

---

## Git

Commit often.

Write meaningful commit messages.

Example:

```
feat(auth): add JWT authentication

fix(users): validate email address

docs: update installation guide
```

---

# Recommended Developer Tools

- Python 3.13+
- uv
- VS Code
- Ruff
- Black
- MyPy
- Pytest
- Git
- Docker
- FastAPI
- SQLAlchemy
- Alembic
- PostgreSQL
- GitHub Actions
- Kubernetes (basic)
- Loguru
- Rich

---

# Quick Commands

```bash
# Create project
uv init

# Create virtual environment
uv venv

# Activate environment
source .venv/bin/activate

# Install package
uv add fastapi

# Install development package
uv add --dev pytest

# Synchronize dependencies
uv sync

# Run application
uv run python main.py

# Run tests
uv run pytest

# Format code
uv run black .

# Lint code
uv run ruff check .

# Type checking
uv run mypy .

# Run FastAPI
uv run uvicorn app.main:app --reload
```

---

# Additional Learning Resources

## Official Documentation

- Python Documentation
- PEP 8 Style Guide
- Python Standard Library
- FastAPI Documentation
- SQLAlchemy Documentation
- Pytest Documentation

---

# Cheat Sheet Summary

You should now be comfortable with:

- Python fundamentals
- Data structures
- Functions
- Object-oriented programming
- Modules and packages
- File handling
- Exception handling
- Iterators and generators
- Decorators
- Context managers
- Type hints
- Async programming
- Standard library essentials
- Testing
- Performance optimization
- Enterprise project structure
- Logging
- Best practices
- Interview preparation

This cheat sheet is designed as a practical reference for day-to-day Python development and interview preparation.