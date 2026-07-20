# PostgreSQL Cheat Sheet

> A practical reference for using **PostgreSQL** with FastAPI, SQLAlchemy, and Alembic.

---

# Table of Contents

1. What is PostgreSQL?
2. Installation
3. Starting PostgreSQL
4. Connecting to PostgreSQL
5. Common psql Commands
6. Creating Users & Databases
7. Roles & Permissions
8. Database Objects
9. PostgreSQL Data Types
10. CRUD Operations
11. Filtering & Sorting
12. Joins
13. Aggregate Functions
14. Constraints
15. Indexes
16. Transactions
17. Views
18. Backup & Restore
19. Connection Strings
20. FastAPI Integration
21. Useful Commands
22. Best Practices
23. Common Errors

---

# What is PostgreSQL?

PostgreSQL (often called **Postgres**) is a powerful, open-source **relational database management system (RDBMS)**.

Features include:

- ACID compliant
- High performance
- Transactions
- Foreign keys
- Views
- Indexes
- JSON support
- Full-text search
- Extensions
- Excellent SQL standards compliance

It is one of the most common databases used in enterprise applications.

---

# Installation

macOS (Homebrew)

```bash
brew install postgresql@17
```

Start PostgreSQL

```bash
brew services start postgresql@17
```

Stop

```bash
brew services stop postgresql@17
```

Restart

```bash
brew services restart postgresql@17
```

Check version

```bash
psql --version
```

---

# Connecting

Default

```bash
psql postgres
```

Specific user

```bash
psql -U adam
```

Specific database

```bash
psql -U adam -d blog_db
```

Remote

```bash
psql \
-h localhost \
-p 5432 \
-U adam \
-d blog_db
```

---

# Common psql Commands

List databases

```sql
\l
```

List users

```sql
\du
```

Connect database

```sql
\c blog_db
```

List tables

```sql
\dt
```

Describe table

```sql
\d users
```

List schemas

```sql
\dn
```

Quit

```sql
\q
```

Clear screen

```sql
\! clear
```

Help

```sql
\?
```

---

# Create Database

```sql
CREATE DATABASE blog_db;
```

---

# Delete Database

```sql
DROP DATABASE blog_db;
```

---

# Create User

```sql
CREATE USER adam
WITH PASSWORD 'password';
```

---

# Grant Privileges

```sql
GRANT ALL PRIVILEGES
ON DATABASE blog_db
TO adam;
```

---

# Change Password

```sql
ALTER USER adam
WITH PASSWORD 'newpassword';
```

---

# Create Table

```sql
CREATE TABLE users (

    id SERIAL PRIMARY KEY,

    username VARCHAR(50),

    email TEXT
);
```

---

# Insert

```sql
INSERT INTO users (

username,
email

)

VALUES (

'Adam',
'adam@email.com'

);
```

---

# Select

```sql
SELECT *

FROM users;
```

---

# Select Specific Columns

```sql
SELECT

username,
email

FROM users;
```

---

# Where

```sql
SELECT *

FROM users

WHERE id = 1;
```

---

# Multiple Conditions

```sql
SELECT *

FROM users

WHERE active = true

AND age > 18;
```

---

# Order By

Ascending

```sql
ORDER BY username;
```

Descending

```sql
ORDER BY id DESC;
```

---

# Limit

```sql
LIMIT 10;
```

---

# Offset

```sql
OFFSET 20;
```

---

# Update

```sql
UPDATE users

SET username='newname'

WHERE id=1;
```

---

# Delete

```sql
DELETE

FROM users

WHERE id=1;
```

---

# Joins

Inner Join

```sql
SELECT *

FROM posts

JOIN users

ON users.id = posts.user_id;
```

Left Join

```sql
LEFT JOIN
```

Right Join

```sql
RIGHT JOIN
```

Full Join

```sql
FULL JOIN
```

---

# Aggregate Functions

Count

```sql
SELECT COUNT(*)
FROM users;
```

Average

```sql
SELECT AVG(age)
FROM users;
```

Maximum

```sql
SELECT MAX(age)
FROM users;
```

Minimum

```sql
SELECT MIN(age)
FROM users;
```

Sum

```sql
SELECT SUM(price)
FROM orders;
```

---

# GROUP BY

```sql
SELECT

country,

COUNT(*)

FROM users

GROUP BY country;
```

---

# HAVING

```sql
HAVING COUNT(*) > 5;
```

---

# Constraints

Primary Key

```sql
PRIMARY KEY
```

Foreign Key

```sql
FOREIGN KEY
```

Unique

```sql
UNIQUE
```

Not Null

```sql
NOT NULL
```

Check

```sql
CHECK
```

Default

```sql
DEFAULT
```

---

# Index

Create

```sql
CREATE INDEX

idx_username

ON users(username);
```

Delete

```sql
DROP INDEX idx_username;
```

---

# Transactions

Start

```sql
BEGIN;
```

Commit

```sql
COMMIT;
```

Rollback

```sql
ROLLBACK;
```

Example

```sql
BEGIN;

UPDATE users
SET balance=100;

COMMIT;
```

---

# View

Create

```sql
CREATE VIEW active_users AS

SELECT *

FROM users

WHERE active=true;
```

Use

```sql
SELECT *

FROM active_users;
```

---

# Backup

```bash
pg_dump blog_db > backup.sql
```

Compressed

```bash
pg_dump -Fc blog_db > backup.dump
```

---

# Restore

SQL

```bash
psql blog_db < backup.sql
```

Custom

```bash
pg_restore

-d blog_db

backup.dump
```

---

# Environment Variables

```env
DATABASE_URL=postgresql+psycopg://user:password@localhost:5432/blog_db
```

---

# SQLAlchemy Connection

```python
DATABASE_URL = "postgresql+psycopg://user:password@localhost/blog_db"
```

---

# FastAPI Flow

```
FastAPI

↓

Pydantic

↓

SQLAlchemy

↓

PostgreSQL

↓

SQLAlchemy

↓

Pydantic

↓

JSON Response
```

---

# Useful psql Meta Commands

| Command | Description |
|----------|-------------|
| `\l` | List databases |
| `\c db` | Connect database |
| `\dt` | List tables |
| `\d table` | Describe table |
| `\du` | List users/roles |
| `\dn` | List schemas |
| `\q` | Quit |
| `\?` | Help |

---

# Common Data Types

| Type | Example |
|------|---------|
| INTEGER | 10 |
| BIGINT | 999999999 |
| SERIAL | Auto increment |
| BOOLEAN | true |
| VARCHAR | "Adam" |
| TEXT | Long text |
| DATE | 2026-07-20 |
| TIME | 15:30 |
| TIMESTAMP | Date & time |
| JSON | JSON document |
| UUID | UUID value |
| BYTEA | Binary data |

---

# Useful Commands

Install

```bash
brew install postgresql@17
```

Start

```bash
brew services start postgresql@17
```

Stop

```bash
brew services stop postgresql@17
```

Connect

```bash
psql postgres
```

Version

```bash
psql --version
```

---

# Best Practices

- Use PostgreSQL for production applications.
- Always use parameterized queries (or SQLAlchemy) to avoid SQL injection.
- Use indexes on frequently queried columns.
- Normalize your database where appropriate.
- Use foreign keys to enforce relationships.
- Store secrets in `.env` files.
- Use Alembic for schema migrations.
- Backup databases regularly.
- Keep transactions short.
- Prefer `TIMESTAMP WITH TIME ZONE` (`TIMESTAMPTZ`) for application timestamps.

---

# Common Errors

### Connection refused

PostgreSQL service is not running.

Start it:

```bash
brew services start postgresql@17
```

---

### Authentication failed

- Incorrect username
- Incorrect password
- User does not exist

---

### Database does not exist

Create it:

```sql
CREATE DATABASE blog_db;
```

---

### Permission denied

Grant privileges:

```sql
GRANT ALL PRIVILEGES
ON DATABASE blog_db
TO adam;
```

---

# PostgreSQL vs SQLite

| PostgreSQL | SQLite |
|------------|---------|
| Client-server database | Embedded database |
| Multi-user | Single file |
| Production ready | Great for development |
| Advanced indexing | Basic indexing |
| High concurrency | Limited concurrency |
| Excellent scalability | Limited scalability |

---

# PostgreSQL + SQLAlchemy + Alembic Workflow

```
SQLAlchemy Models

        ↓

Alembic Migration

        ↓

PostgreSQL Database

        ↓

FastAPI CRUD Operations

        ↓

JSON / HTML Response
```

---

# Remember

PostgreSQL has four primary responsibilities:

1. Store application data.
2. Execute SQL queries efficiently.
3. Maintain data integrity through constraints and transactions.
4. Scale reliably for production workloads.

SQLAlchemy communicates with PostgreSQL through a database driver (such as `psycopg`), while Alembic manages schema changes over time.