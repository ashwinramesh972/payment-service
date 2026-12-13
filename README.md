# payment-service

Payment service — Stripe checkout, subscriptions, refunds and webhooks. Publishes payment events on Redis Streams so the calling project can react.

A standalone Flask service built to be reused across my projects. First used by
[Evenza](https://github.com/ashwinramesh972/Evenza).

> **Status: work in progress.** The service skeleton, Docker setup and CI are in place; the Stripe checkout, subscription, refund and webhook endpoints are being built next.

**Stack:** Flask · SQLAlchemy · PostgreSQL · Redis · Docker

## Run it on its own

```bash
cp .env.example .env
docker compose up --build
```

Service: http://localhost:5002/health · Postgres: localhost:5434

## Use it in a project

Clone this repo next to the project and build it from the project's compose file:

```yaml
payments:
  build: ../payment-service
  environment:
    DATABASE_URL: postgresql+psycopg://user:pass@postgres:5432/myproject_payments_db
  ports:
    - "5002:5000"
```

Each project runs its own copy with its own database — only the `.env` changes.

## Develop without Docker

```bash
python -m venv .venv && source .venv/bin/activate   # .venv\Scripts\activate on Windows
pip install -r requirements.txt -r requirements-dev.txt
pytest
```

## Credits

Designed and built by Ashwin P, pair-programming with [Claude](https://claude.ai) (Anthropic).
