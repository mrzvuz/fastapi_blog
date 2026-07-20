# Docker Cheat Sheet

> A practical reference for using **Docker** to build, package, run, and deploy FastAPI and AI applications.

---

# Table of Contents

1. What is Docker?
2. Installation
3. Docker Architecture
4. Images
5. Containers
6. Dockerfile
7. Building Images
8. Running Containers
9. Volumes
10. Networks
11. Environment Variables
12. Docker Compose
13. Multi-Stage Builds
14. Health Checks
15. Logs
16. Debugging
17. Cleanup
18. FastAPI Example
19. PostgreSQL Example
20. Useful Commands
21. Best Practices
22. Common Errors

---

# What is Docker?

Docker is a platform that packages applications and their dependencies into **containers**.

A container includes:

- Application code
- Runtime
- Libraries
- Dependencies
- Configuration

This ensures the application behaves consistently across different environments.

---

# Why Docker?

Without Docker:

```
Developer Machine

↓

"It works on my computer."

↓

Production

↓

Application fails
```

With Docker:

```
Developer

↓

Docker Image

↓

Docker Container

↓

Same behavior everywhere
```

---

# Docker Architecture

```
Docker Client

        ↓

Docker Engine

        ↓

Images

        ↓

Containers
```

---

# Installation

macOS (Homebrew)

```bash
brew install --cask docker
```

Or install **Docker Desktop** from the official website.

Verify installation

```bash
docker --version
```

```bash
docker compose version
```

---

# Core Concepts

| Object | Description |
|----------|-------------|
| Image | Blueprint for a container |
| Container | Running instance of an image |
| Dockerfile | Instructions to build an image |
| Volume | Persistent storage |
| Network | Communication between containers |
| Registry | Stores Docker images |

---

# Images

Download image

```bash
docker pull python:3.13
```

List images

```bash
docker images
```

Remove image

```bash
docker rmi IMAGE_ID
```

---

# Containers

Run

```bash
docker run nginx
```

Detached mode

```bash
docker run -d nginx
```

Interactive shell

```bash
docker run -it python:3.13 bash
```

List running containers

```bash
docker ps
```

List all containers

```bash
docker ps -a
```

Stop

```bash
docker stop CONTAINER_ID
```

Start

```bash
docker start CONTAINER_ID
```

Restart

```bash
docker restart CONTAINER_ID
```

Remove

```bash
docker rm CONTAINER_ID
```

---

# Dockerfile

Example

```dockerfile
FROM python:3.13-slim

WORKDIR /app

COPY pyproject.toml .

RUN pip install uv

COPY . .

CMD ["uv", "run", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

# Common Dockerfile Instructions

```
FROM

WORKDIR

COPY

ADD

RUN

CMD

ENTRYPOINT

ENV

EXPOSE

ARG

LABEL

USER

HEALTHCHECK
```

---

# Build Image

```bash
docker build -t fastapi-blog .
```

Tag

```bash
docker build -t fastapi-blog:v1 .
```

---

# Run Container

```bash
docker run fastapi-blog
```

Map port

```bash
docker run -p 8000:8000 fastapi-blog
```

Detached

```bash
docker run -d -p 8000:8000 fastapi-blog
```

Container name

```bash
docker run \
--name blog-api \
-p 8000:8000 \
fastapi-blog
```

---

# Execute Inside Container

```bash
docker exec -it blog-api bash
```

---

# Logs

```bash
docker logs blog-api
```

Follow

```bash
docker logs -f blog-api
```

---

# Inspect

```bash
docker inspect blog-api
```

---

# Copy Files

Host → Container

```bash
docker cp file.txt blog-api:/app/
```

Container → Host

```bash
docker cp blog-api:/app/log.txt .
```

---

# Volumes

Create

```bash
docker volume create postgres-data
```

List

```bash
docker volume ls
```

Mount

```bash
docker run \
-v postgres-data:/var/lib/postgresql/data \
postgres:17
```

---

# Bind Mount

```bash
docker run \
-v $(pwd):/app \
fastapi-blog
```

Useful during development because changes on your machine are immediately visible inside the container.

---

# Networks

Create

```bash
docker network create blog-network
```

List

```bash
docker network ls
```

Run

```bash
docker run \
--network blog-network \
postgres:17
```

---

# Environment Variables

```bash
docker run \

-e DATABASE_URL=postgresql://... \

fastapi-blog
```

---

# .env File

```bash
docker run \
--env-file .env \
fastapi-blog
```

---

# Docker Compose

Example

```yaml
services:

  api:

    build: .

    ports:

      - "8000:8000"

  postgres:

    image: postgres:17
```

---

# Docker Compose Commands

Start

```bash
docker compose up
```

Detached

```bash
docker compose up -d
```

Stop

```bash
docker compose down
```

Rebuild

```bash
docker compose up --build
```

---

# Multi-Stage Build

```dockerfile
FROM python:3.13 AS builder

...

FROM python:3.13-slim

COPY --from=builder /app .
```

Benefits

- Smaller image
- Faster downloads
- Better security

---

# Health Check

```dockerfile
HEALTHCHECK CMD curl \
--fail \
http://localhost:8000 \
|| exit 1
```

---

# Cleanup

Remove stopped containers

```bash
docker container prune
```

Remove unused images

```bash
docker image prune
```

Remove everything unused

```bash
docker system prune
```

Remove volumes

```bash
docker volume prune
```

---

# FastAPI Example

Run API

```bash
docker run \

-p 8000:8000 \

fastapi-blog
```

Open

```
http://localhost:8000
```

Swagger

```
http://localhost:8000/docs
```

---

# PostgreSQL Example

```bash
docker run \

--name postgres \

-e POSTGRES_PASSWORD=password \

-p 5432:5432 \

postgres:17
```

---

# Common Commands

Images

```bash
docker images
```

Containers

```bash
docker ps
```

Volumes

```bash
docker volume ls
```

Networks

```bash
docker network ls
```

System

```bash
docker system df
```

---

# Debugging

Container exits immediately

```bash
docker logs CONTAINER
```

Open shell

```bash
docker exec -it CONTAINER bash
```

Inspect

```bash
docker inspect CONTAINER
```

---

# Typical FastAPI Workflow

```
Source Code

↓

Dockerfile

↓

Docker Image

↓

Docker Container

↓

FastAPI

↓

Browser
```

---

# Docker Development Workflow

```
Edit Code

↓

docker build

↓

docker run

↓

Test

↓

Push Image

↓

Deploy
```

---

# Best Practices

- Use official base images.
- Keep images small.
- Use `.dockerignore`.
- Use multi-stage builds.
- Never store secrets in images.
- Use environment variables.
- Pin image versions (avoid `latest`).
- Keep one main process per container.
- Mount volumes during development.
- Use Docker Compose for multi-container applications.

---

# Common Errors

### Port already in use

```
Bind for 8000 failed
```

Solution

```bash
lsof -i :8000
```

Kill process or use another port.

---

### Image not found

```
Unable to find image
```

Run

```bash
docker pull IMAGE
```

---

### Permission denied

Docker Desktop not running.

---

### Container exits immediately

Inspect logs

```bash
docker logs CONTAINER
```

---

### No space left

Cleanup

```bash
docker system prune
```

---

# Useful Commands

Build

```bash
docker build -t app .
```

Run

```bash
docker run app
```

List

```bash
docker ps
```

Logs

```bash
docker logs app
```

Shell

```bash
docker exec -it app bash
```

Compose

```bash
docker compose up
```

Cleanup

```bash
docker system prune
```

---

# Docker vs Virtual Machine

| Docker | Virtual Machine |
|----------|-----------------|
| Shares host OS kernel | Full guest OS |
| Lightweight | Heavy |
| Starts in seconds | Starts in minutes |
| Small images | Large disk usage |
| Excellent for microservices | Better for complete OS isolation |

---

# Docker + FastAPI Architecture

```
                Browser
                    │
                    ▼
          FastAPI Container
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
 PostgreSQL Container      Redis Container
```

---

# Remember

Docker has five primary responsibilities:

1. Package your application and its dependencies.
2. Ensure consistent execution across environments.
3. Isolate applications in lightweight containers.
4. Simplify deployment and scaling.
5. Enable reproducible development workflows.

Docker is one of the foundational technologies for modern backend, cloud, DevOps, AI Platform, and FDE engineering.