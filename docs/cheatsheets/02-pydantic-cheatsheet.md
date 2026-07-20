# Pydantic Cheat Sheet

> A practical reference for using **Pydantic v2** with FastAPI and modern Python applications.

---

# Table of Contents

1. What is Pydantic?
2. Installation
3. BaseModel
4. Basic Types
5. Optional Fields
6. Default Values
7. Field()
8. Type Constraints
9. Common Field Types
10. Nested Models
11. Lists & Dictionaries
12. Aliases
13. Computed Fields
14. Validators
15. Model Validators
16. Serialization
17. Parsing
18. model_dump()
19. model_validate()
20. Configuration
21. BaseSettings
22. FastAPI Integration
23. Common Validation Errors
24. Best Practices
25. Useful Commands

---

# What is Pydantic?

Pydantic is a **data validation and serialization library**.

It converts raw Python data into strongly typed Python objects.

Example:

```python
data = {"name": "Adam", "age": "40"}
```

Pydantic automatically converts:

```text
"40"
```

into

```text
40
```

while validating the data.

---

# Installation

```bash
uv add pydantic

uv add pydantic-settings

uv add email-validator
```

---

# BaseModel

Every Pydantic model inherits from `BaseModel`.

```python
from pydantic import BaseModel


class User(BaseModel):
    name: str
    age: int
```

Create an object:

```python
user = User(name="Adam", age=40)
```

---

# Basic Types

```python
class User(BaseModel):
    name: str
    age: int
    salary: float
    active: bool
```

Supported types include:

```
str
int
float
bool
bytes
list
tuple
set
dict
datetime
date
time
UUID
Decimal
Path
Enum
```

---

# Optional Fields

```python
from typing import Optional


class User(BaseModel):
    middle_name: Optional[str] = None
```

or (Python 3.10+)

```python
middle_name: str | None = None
```

---

# Default Values

```python
class User(BaseModel):
    active: bool = True
```

---

# Field()

```python
from pydantic import Field


class User(BaseModel):
    username: str = Field(min_length=3, max_length=30)
```

---

# Common Field Options

```
default

default_factory

title

description

examples

gt

ge

lt

le

min_length

max_length

pattern

frozen

alias
```

---

# Numeric Constraints

```python
age: int = Field(ge=18, le=65)
```

Meaning

```
>=18

<=65
```

---

# String Constraints

```python
username: str = Field(min_length=3, max_length=20, pattern=r"^[a-zA-Z]+$")
```

---

# Common Field Types

Email

```python
from pydantic import EmailStr

email: EmailStr
```

URL

```python
from pydantic import HttpUrl

website: HttpUrl
```

UUID

```python
from uuid import UUID

id: UUID
```

Datetime

```python
from datetime import datetime

created_at: datetime
```

---

# Nested Models

```python
class Address(BaseModel):
    city: str
    country: str


class User(BaseModel):
    name: str
    address: Address
```

---

# Lists

```python
class User(BaseModel):
    hobbies: list[str]
```

---

# Dictionaries

```python
metadata: dict[str, str]
```

---

# List of Models

```python
class Blog(BaseModel):
    comments: list[Comment]
```

---

# Aliases

```python
name: str = Field(alias="fullName")
```

Input

```json
{
    "fullName": "Adam"
}
```

---

# Computed Fields

```python
from pydantic import computed_field


class Rectangle(BaseModel):
    width: int

    height: int

    @computed_field
    @property
    def area(self):

        return self.width * self.height
```

---

# Field Validator

```python
from pydantic import field_validator


class User(BaseModel):
    username: str

    @field_validator("username")
    @classmethod
    def validate_username(cls, value):

        return value.strip()
```

---

# Multiple Fields

```python
@field_validator(
    "first_name",
    "last_name"
)
```

---

# Model Validator

```python
from pydantic import model_validator


class User(BaseModel):
    password: str

    confirm_password: str

    @model_validator(mode="after")
    def passwords_match(self):

        if self.password != self.confirm_password:
            raise ValueError("Passwords do not match")

        return self
```

---

# Serialization

Convert model to dictionary

```python
user.model_dump()
```

JSON

```python
user.model_dump_json()
```

---

# Validation

Validate arbitrary data

```python
User.model_validate(data)
```

---

# Copy

```python
user.model_copy()
```

Update

```python
user.model_copy(update={"age": 41})
```

---

# Configuration

```python
from pydantic import ConfigDict


class User(BaseModel):
    model_config = ConfigDict(extra="forbid", frozen=False, validate_assignment=True)
```

Common options

```
extra

strict

validate_assignment

populate_by_name

from_attributes

str_strip_whitespace

use_enum_values
```

---

# BaseSettings

```python
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    database_url: str

    secret_key: str

    debug: bool = False

    model_config = {"env_file": ".env"}


settings = Settings()
```

---

# FastAPI Example

```python
class UserCreate(BaseModel):
    username: str

    email: EmailStr

    password: str
```

Endpoint

```python
@app.post("/users")
def create_user(user: UserCreate):
    return user
```

---

# Validation Errors

```python
ValidationError
```

FastAPI returns

```
422

Unprocessable Entity
```

automatically.

---

# Useful Methods

```
model_dump()

model_dump_json()

model_validate()

model_copy()

model_fields

model_json_schema()
```

---

# Common Imports

```python
from pydantic import BaseModel

from pydantic import Field

from pydantic import EmailStr

from pydantic import HttpUrl

from pydantic import field_validator

from pydantic import model_validator

from pydantic import computed_field

from pydantic import ConfigDict
```

---

# FastAPI Request Lifecycle

```
Incoming JSON

↓

Pydantic Validation

↓

Python Object

↓

Business Logic

↓

Database

↓

Pydantic Response Model

↓

JSON Response
```

---

# Best Practices

- Always use type hints.
- Keep validation inside Pydantic models.
- Use nested models instead of dictionaries where appropriate.
- Prefer `Field()` over manual validation for simple constraints.
- Use `EmailStr` for email validation.
- Keep request and response models separate.
- Store configuration in `BaseSettings`.
- Use validators only for business-specific rules.
- Use descriptive field names.
- Leverage `model_dump()` instead of accessing `__dict__`.

---

# Pydantic vs Dataclass

| Feature | Pydantic | Dataclass |
|---------|----------|-----------|
| Type Validation | ✅ | ❌ |
| JSON Serialization | ✅ | ❌ |
| Automatic Parsing | ✅ | ❌ |
| FastAPI Integration | ✅ | ❌ |
| Environment Variables | ✅ | ❌ |
| Request Validation | ✅ | ❌ |
| Built-in Constraints | ✅ | ❌ |

---

# Useful Packages

```bash
uv add pydantic

uv add pydantic-settings

uv add email-validator
```

---

# Official Documentation

https://docs.pydantic.dev/

https://fastapi.tiangolo.com/

---

# Remember

Pydantic has three primary responsibilities:

1. Validate data
2. Parse data into Python objects
3. Serialize Python objects back to JSON

FastAPI relies on Pydantic to ensure that the data entering and leaving your API is correct, predictable, and well-defined.