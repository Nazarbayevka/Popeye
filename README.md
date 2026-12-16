---
subtitle:   Poll application
author:     Victor TRENCIC
version:    0.2.0
---

A small web poll application: users vote on one page and watch the results update live on another. It is made of three services, backed by Redis and PostgreSQL.

## Architecture

```
poll --(RPUSH votes)--> Redis --(BLPOP votes)--> worker --(UPSERT)--> PostgreSQL <--(SELECT)-- result
```

Each service is described in its own README: [poll](poll/README.md), [worker](worker/README.md), [result](result/README.md).

`schema.sql`, at the root of this directory, must be applied to the PostgreSQL database before the worker or the result service can do anything useful: it creates the `votes` table they both depend on.

## Environment variables

### poll

| Env var | Required | Default |
|---|---|---|
| `REDIS_HOST` | yes | - |
| `REDIS_PASSWORD` | no | none (no auth) |
| `OPTION_A` | no | `Ansible` |
| `OPTION_B` | no | `Chef` |
| `OPTION_C` | no | `Puppet` |
| `OPTION_D` | no | `SaltStack` |

### worker

| Env var | Required | Default |
|---|---|---|
| `REDIS_HOST` | yes | - |
| `REDIS_PASSWORD` | no | none (no auth) |
| `POSTGRES_HOST` | yes | - |
| `POSTGRES_PORT` | yes | - |
| `POSTGRES_DB` | yes | - |
| `POSTGRES_USER` | yes | - |
| `POSTGRES_PASSWORD` | yes | - |

### result

| Env var | Required | Default |
|---|---|---|
| `POSTGRES_HOST` | yes | - |
| `POSTGRES_PORT` | yes | - |
| `POSTGRES_DB` | yes | - |
| `POSTGRES_USER` | yes | - |
| `POSTGRES_PASSWORD` | yes | - |

## Backing services

This application expects:

- **Redis 8.x**, listening on port 6379. It may be protected with a password (`requirepass`); if so, set `REDIS_PASSWORD` above.
- **PostgreSQL 18**, with `schema.sql` applied to the target database beforehand.

## Run locally

You need Docker Engine, Docker Compose v2, and access to the registries
and package repositories needed to build the images.

From the project directory, create a local `.env` file next to `compose.yaml`.
Add this line and replace the placeholder with a password of your choice:

```dotenv
POSTGRES_PASSWORD=replace_with_your_own_password
```

Do not commit `.env`. It is excluded by `.gitignore`.

Build the three application images without using the build cache, then
start all five services:

```bash
docker compose build --no-cache
docker compose up -d
docker compose ps
```

Open [Poll](http://localhost:8080) and [Result](http://localhost:8081).
Submit a vote on Poll and check that the totals update on Result.
If Docker runs inside a VM, use the exposed VM address or configure port
forwarding for ports 8080 and 8081 to open the pages from the host.

To stop the stack without deleting the database volume:

```bash
docker compose down
```

If your Docker setup requires `sudo`, prefix the Docker commands with it.

## CI checks

GitHub Actions builds the Poll, Worker, and Result images and starts the
five-service Compose stack. It checks that the application containers run
with a nonzero UID and that a test vote reaches PostgreSQL. The browser
demo is a separate manual check.