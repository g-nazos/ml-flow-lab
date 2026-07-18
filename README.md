# ml-flow-lab

Self-hosted MLflow tracking server backed by PostgreSQL.

## Setup

Create a `.env` file:

```env
POSTGRES_USER=mlflow
POSTGRES_PASSWORD=changeme
```

## Build & Start

```bash
docker compose build
docker compose up -d
```

MLflow UI: http://127.0.0.1:5000

## Stop

```bash
docker compose down
```