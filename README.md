# Jira Docker Environment

Automated Jira production and test environment deployment using Docker Compose.

## Features
- Production Jira instance with PostgreSQL
- Quick test environment cloning
- Automated backup/restore scripts
- Infrastructure as Code

## Stack
- Jira Software Server 11.3.0
- PostgreSQL 15
- Docker Compose

## Quick Start

Create a local `.env` file and set a unique password:

```bash
cp .env.example .env
```

Replace the placeholder in `.env`, then start the desired environment:

```bash
docker compose -f docker-compose.prod.yml up -d
# or
docker compose -f docker-compose.test.yml up -d
```

The `.env` file is excluded from Git. Do not commit it or share its contents.
