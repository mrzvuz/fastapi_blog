# Alembic Cheat Sheet

> A practical reference for using **Alembic** to manage database schema migrations with SQLAlchemy and FastAPI.

---

# Table of Contents

1. What is Alembic?
2. Installation
3. Why Use Migrations?
4. Project Structure
5. Initialize Alembic
6. Configuration
7. Database URL
8. env.py
9. Import Metadata
10. Creating Migrations
11. Applying Migrations
12. Rolling Back Migrations
13. Migration Files
14. Auto-Generated Migrations
15. Manual Migrations
16. Common Operations
17. Viewing Migration History
18. Branching
19. Best Practices
20. Common Errors
21. Useful Commands

---

# What is Alembic?

Alembic is SQLAlchemy's official **database migration tool**.

It tracks changes to your database schema over time.

Instead of manually changing your database, Alembic generates migration scripts that can be version controlled and safely applied.

---

# Why Use Alembic?

Imagine your original table:

```
Users

id
username
email
```

Later you add:

```
created_at
```

Without Alembic you would manually execute SQL:

```sql
ALTER TABLE users
ADD COLUMN created_at TIMESTAMP;
```

With Alembic:

```
Update SQLAlchemy Model

↓

Generate Migration

↓

Review Migration

↓

Apply Migration
```

Everything is version controlled.

---

# Installation

```bash
uv add alembic
```

Typically installed together with:

```bash
uv add sqlalchemy

uv add psycopg[binary]
```

---

# Typical Project Structure

```
project/

├── alembic.ini
├── alembic/
│   ├── env.py
│   ├── script.py.mako
│   ├── versions/
│   └── README
│
├── app/
│   ├── models.py
│   ├── database.py
│   └── main.py
```

---

# Initialize Alembic

```bash
alembic init alembic
```

Creates

```
alembic/

alembic.ini
```

---

# Generated Files

```
alembic/

├── env.py
├── script.py.mako
├── versions/
```

---

# alembic.ini

Contains:

- Database connection
- Logging
- Migration configuration

Example

```ini
sqlalchemy.url = sqlite:///blog.db
```

Most FastAPI projects override this inside `env.py`.

---

# env.py

This is the most important Alembic file.

Responsibilities:

- Load SQLAlchemy metadata
- Connect to database
- Generate migrations
- Apply migrations

---

# Import Metadata

Example

```python
from app.database import Base

target_metadata = Base.metadata
```

Alembic compares

```
Models

↓

Database

↓

Detect Differences
```

---

# Database URL

Example

```python
from app.config import settings

config.set_main_option("sqlalchemy.url", settings.database_url)
```

---

# Create Migration

```bash
alembic revision --autogenerate -m "Create users table"
```

Output

```
Generating migration...
```

Creates

```
alembic/

versions/

9f84e21_create_users.py
```

---

# Migration File

Example

```python
def upgrade(): ...


def downgrade(): ...
```

---

# Upgrade

Apply latest migration

```bash
alembic upgrade head
```

---

# Upgrade One Step

```bash
alembic upgrade +1
```

---

# Downgrade One Step

```bash
alembic downgrade -1
```

---

# Downgrade to Specific Revision

```bash
alembic downgrade a8e34d2
```

---

# Downgrade Everything

```bash
alembic downgrade base
```

---

# Migration History

```bash
alembic history
```

---

# Current Revision

```bash
alembic current
```

---

# Show Current SQL

```bash
alembic current --verbose
```

---

# Show Heads

```bash
alembic heads
```

---

# Show Branches

```bash
alembic branches
```

---

# Create Empty Migration

```bash
alembic revision -m "Add indexes"
```

No auto detection.

Useful for:

- Raw SQL
- Stored procedures
- Data migrations

---

# Auto Generate Migration

```bash
alembic revision \
--autogenerate \
-m "Add comments table"
```

Alembic compares

```
SQLAlchemy Models

↓

Existing Database

↓

Migration Script
```

---

# Common Operations

## Add Table

```python
op.create_table(...)
```

---

## Drop Table

```python
op.drop_table(...)
```

---

## Add Column

```python
op.add_column(...)
```

---

## Drop Column

```python
op.drop_column(...)
```

---

## Rename Column

```python
op.alter_column(...)
```

---

## Create Index

```python
op.create_index(...)
```

---

## Drop Index

```python
op.drop_index(...)
```

---

## Create Foreign Key

```python
op.create_foreign_key(...)
```

---

## Execute Raw SQL

```python
op.execute("UPDATE users SET active = true")
```

---

# Upgrade Function

Executed when moving forward.

```python
def upgrade():

    op.create_table(...)
```

---

# Downgrade Function

Executed when rolling back.

```python
def downgrade():

    op.drop_table(...)
```

---

# Migration Workflow

```
Modify SQLAlchemy Model

↓

Generate Migration

↓

Review Migration

↓

Apply Migration

↓

Commit to Git
```

---

# SQLAlchemy + Alembic Flow

```
Python Models

↓

Base.metadata

↓

Alembic

↓

Migration File

↓

Database Schema
```

---

# Common Errors

## Forgot Metadata

```python
target_metadata = Base.metadata
```

Without it

```
No changes detected.
```

---

## Forgot Upgrade

Created migration?

You still need:

```bash
alembic upgrade head
```

---

## Edited Database Manually

Don't.

Always use migrations.

---

## Deleted Migration Files

Never delete migrations after they have been shared with a team.

---

## Multiple Heads

Occurs when two developers create migrations independently.

Check

```bash
alembic heads
```

---

# Best Practices

- Use one migration per logical change.
- Review autogenerated migrations before applying them.
- Keep migrations small and focused.
- Never edit production databases manually.
- Commit migration files to Git.
- Give migrations meaningful names.
- Test migrations before deployment.
- Keep models and migrations synchronized.
- Prefer autogenerated migrations, but verify them.
- Use PostgreSQL in production.

---

# Useful Commands

Initialize

```bash
alembic init alembic
```

Generate migration

```bash
alembic revision \
--autogenerate \
-m "message"
```

Upgrade

```bash
alembic upgrade head
```

Downgrade

```bash
alembic downgrade -1
```

Current version

```bash
alembic current
```

History

```bash
alembic history
```

Heads

```bash
alembic heads
```

Branches

```bash
alembic branches
```

---

# Common Files

```
alembic.ini

env.py

versions/

script.py.mako
```

---

# Alembic vs SQLAlchemy

| SQLAlchemy | Alembic |
|------------|----------|
| Defines models | Tracks schema changes |
| Creates queries | Creates migrations |
| CRUD operations | Schema versioning |
| Connects to database | Updates database |
| ORM | Migration tool |

---

# Remember

Alembic has four primary responsibilities:

1. Detect changes in SQLAlchemy models.
2. Generate version-controlled migration scripts.
3. Upgrade database schemas safely.
4. Roll back schema changes when necessary.

Think of SQLAlchemy as the tool that **defines** your database, while Alembic is the tool that **evolves** it over time.