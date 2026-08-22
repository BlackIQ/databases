# Database and Tools

Here I gather databases and tools. This repository contains 2 docker compose files. One for databases: PostgreSQL 18, TimescaleDB 18, MongoDB 8.0, Redis 8.8.1 and RabbitMQ 4. Second is tools. pgAdmin 4.9 and Redis Insight 3.8.

## Compose files

Here are 2 `docker-compose.yml` files:

### Databases

Databases are:

- PostgreSQL: 18
- TimescaleDB: 18
- Redis: 8.8.1
- MongoDB: 8.0
- RabbitMQ: 4

### Tools

To manage and monitor those databases I added 2 tools:

- pgAdmin: 4.9
- Redis Insight: 3.8

## Setup

Alright, let's clone it and run them.

### Clone

Simple, just clone repository:

```bash
git clone https://github.com/BlackIQ/databases
```

and:

```bash
cd databases
```

### Configuration

Copy `.env.example` file to `.env` and fill variables like `TIMESCALEDB_USER`, `REDIS_PASSWORD` or anything else.

### Run

Just run this command in root of repository to run databases:

```bash
docker compose -p databases up -d
```

And for tools go insight `tools` directory with `cd tools` and:

```bash
docker compose -p tools up -d
```
