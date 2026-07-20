
# SQLAlchemy Cheat Sheet

> A practical reference for using **SQLAlchemy 2.x ORM** with FastAPI.

---

# Table of Contents

1. What is SQLAlchemy?
2. Installation
3. ORM vs SQL
4. Project Structure
5. Engine
6. Declarative Base
7. Models
8. Columns
9. Data Types
10. Primary Keys
11. Foreign Keys
12. Relationships
13. Creating Tables
14. Sessions
15. CRUD Operations
16. Queries
17. Filtering
18. Ordering
19. Pagination
20. Transactions
21. Async SQLAlchemy
22. Best Practices
23. Common Errors
24. Useful Commands

---

# What is SQLAlchemy?

SQLAlchemy is Python's most popular ORM (Object Relational Mapper).

It allows you to work with database tables as Python classes instead of writing raw SQL.

Instead of:

```sql
SELECT * FROM users;
```

you can write:

```python
session.query(User).all()
```

or (SQLAlchemy 2.x)

```python
session.execute(select(User)).scalars().all()
```

---

# Installation

```bash
uv add sqlalchemy

uv add alembic

uv add psycopg[binary]
```

SQLite

```bash
uv add aiosqlite
```

---

# ORM vs SQL

SQL

```sql
SELECT *
FROM users
WHERE age > 18;
```

ORM

```python
select(User).where(User.age > 18)
```

---

# Typical Project Structure

```
app/

├── database.py
├── models.py
├── schemas.py
├── crud.py
├── routers/
├── services/
└── main.py
```

---

# Create Engine

```python
from sqlalchemy import create_engine

DATABASE_URL = "sqlite:///blog.db"

engine = create_engine(DATABASE_URL, echo=True)
```

---

# Declarative Base

```python
from sqlalchemy.orm import DeclarativeBase


class Base(DeclarativeBase):
    pass
```

Every model inherits from Base.

---

# Create a Model

```python
from sqlalchemy import String
from sqlalchemy.orm import Mapped
from sqlalchemy.orm import mapped_column


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)

    username: Mapped[str] = mapped_column(String(50))

    email: Mapped[str]
```

---

# Common Data Types

```
Integer

String

Text

Boolean

Float

Numeric

Date

Time

DateTime

JSON

UUID

LargeBinary
```

---

# Primary Key

```python
id: Mapped[int] = mapped_column(primary_key=True)
```

---

# Nullable

```python
name: Mapped[str] = mapped_column(nullable=False)
```

---

# Unique

```python
email: Mapped[str] = mapped_column(unique=True)
```

---

# Default Value

```python
active: Mapped[bool] = mapped_column(default=True)
```

---

# Foreign Key

```python
from sqlalchemy import ForeignKey

user_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
```

---

# One-to-Many Relationship

```python
class User(Base):
    posts = relationship("Post", back_populates="author")
```

```python
class Post(Base):
    author = relationship("User", back_populates="posts")
```

---

# Create Tables

```python
Base.metadata.create_all(bind=engine)
```

---

# Session

```python
from sqlalchemy.orm import Session
```

Session lifecycle

```
Open Session

↓

Query

↓

Insert / Update

↓

Commit

↓

Close
```

---

# Session Factory

```python
from sqlalchemy.orm import sessionmaker

SessionLocal = sessionmaker(bind=engine)
```

---

# Create Session

```python
db = SessionLocal()
```

---

# Insert

```python
user = User(username="adam")

db.add(user)

db.commit()

db.refresh(user)
```

---

# Select All

SQLAlchemy 2.x

```python
from sqlalchemy import select

users = db.execute(select(User)).scalars().all()
```

---

# Select One

```python
user = db.execute(select(User).where(User.id == 1)).scalar_one_or_none()
```

---

# Filter

```python
select(User).where(User.age > 18)
```

---

# Multiple Filters

```python
select(User).where(User.age > 18, User.active == True)
```

---

# Order By

```python
select(User).order_by(User.username)
```

Descending

```python
from sqlalchemy import desc

select(User).order_by(desc(User.id))
```

---

# Limit

```python
select(User).limit(10)
```

---

# Offset

```python
select(User).offset(20)
```

---

# Pagination

```python
select(User)

.limit(10)

.offset(20)
```

---

# Update

```python
user.username = "newname"

db.commit()

db.refresh(user)
```

---

# Delete

```python
db.delete(user)

db.commit()
```

---

# Rollback

```python
db.rollback()
```

---

# Transactions

```python
try:
    db.commit()

except:
    db.rollback()
```

---

# Dependency Injection (FastAPI)

```python
def get_db():

    db = SessionLocal()

    try:
        yield db

    finally:
        db.close()
```

Use

```python
db: Session = Depends(get_db)
```

---

# Async Engine

```python
from sqlalchemy.ext.asyncio import create_async_engine
```

---

# Async Session

```python
from sqlalchemy.ext.asyncio import AsyncSession
```

---

# Async Query

```python
result = await db.execute(select(User))

users = result.scalars().all()
```

---

# Common SQLAlchemy Imports

```python
from sqlalchemy import select

from sqlalchemy import ForeignKey

from sqlalchemy import String

from sqlalchemy import Integer

from sqlalchemy.orm import relationship

from sqlalchemy.orm import Session

from sqlalchemy.orm import Mapped

from sqlalchemy.orm import mapped_column
```

---

# FastAPI Flow

```
HTTP Request

↓

FastAPI

↓

Pydantic

↓

SQLAlchemy

↓

Database

↓

SQLAlchemy

↓

Pydantic

↓

JSON Response
```

---

# Common Errors

### Forgot commit

```python
db.add(user)
```

Nothing is saved until:

```python
db.commit()
```

---

### Forgot refresh

```python
db.refresh(user)
```

Needed to get generated values like:

- id
- timestamps

---

### Forgot close

Always close sessions.

Use dependency injection.

---

### Missing ForeignKey

Relationships require matching foreign keys.

---

### Forgot create_all()

```python
Base.metadata.create_all(bind=engine)
```

---

# Best Practices

- Use SQLAlchemy 2.x syntax.
- Keep models in `models.py`.
- Separate Pydantic schemas from ORM models.
- Use dependency injection for sessions.
- Keep database logic outside routes.
- Use transactions for multiple writes.
- Prefer PostgreSQL in production.
- Use Alembic for schema migrations.
- Use async only when it benefits your workload.
- Keep relationships explicit with `back_populates`.

---

# Useful Commands

Install

```bash
uv add sqlalchemy
```

PostgreSQL

```bash
uv add psycopg[binary]
```

Alembic

```bash
uv add alembic
```

SQLite

```bash
uv add aiosqlite
```

---

# SQLAlchemy vs Raw SQL

| SQLAlchemy ORM | Raw SQL |
|---------------|---------|
| Python objects | SQL statements |
| Database agnostic | Database specific |
| Type-safe | Manual mapping |
| Easier maintenance | More control |
| Excellent FastAPI integration | Manual integration |

---

# Remember

SQLAlchemy has four primary responsibilities:

1. Connect to the database.
2. Map Python classes to database tables.
3. Execute queries.
4. Manage database sessions and transactions.

FastAPI relies on SQLAlchemy to persist and retrieve data, while Pydantic validates the data entering and leaving your application.