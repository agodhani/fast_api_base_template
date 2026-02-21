# FastAPI Base Template

A production-ready FastAPI backend template for full-stack development.

## Stack

- **FastAPI** — async web framework
- **PostgreSQL** — database
- **SQLAlchemy 2** — async ORM
- **Alembic** — migrations
- **JWT** — access + refresh token auth
- **uv** — package management
- **Docker + Compose** — containerised dev/prod

## Getting started

### 1. Copy and rename

```bash
cp -r fast_api_base_template/ my-project-backend
cd my-project-backend
```

### 2. Configure environment

```bash
cp .env.example .env
# Edit .env — set SECRET_KEY, POSTGRES_*, CORS_ORIGINS
```

Generate a secure secret key:
```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

### 3. Install dependencies

```bash
uv sync
```

### 4. Run with Docker Compose (recommended)

```bash
docker compose up --build
```

### 5. Run locally (requires a running Postgres)

```bash
# Apply migrations
uv run alembic upgrade head

# Start dev server
uv run uvicorn app.main:app --reload
```

API docs: http://localhost:8000/api/v1/openapi.json
Swagger UI: http://localhost:8000/docs

## Migrations

```bash
# Create a new migration after changing models
uv run alembic revision --autogenerate -m "describe change"

# Apply migrations
uv run alembic upgrade head

# Rollback one step
uv run alembic downgrade -1
```

## Project structure

```
app/
├── api/
│   ├── deps.py              # get_db, get_current_user dependencies
│   └── v1/
│       ├── router.py        # aggregates all v1 endpoints
│       └── endpoints/
│           ├── auth.py      # /register, /login, /me
│           └── health.py    # /health
├── core/
│   ├── config.py            # pydantic-settings (reads .env)
│   └── security.py          # JWT creation, password hashing
├── db/
│   ├── base.py              # SQLAlchemy DeclarativeBase
│   └── session.py           # async engine + sessionmaker
├── models/
│   └── user.py              # User ORM model
├── schemas/
│   ├── auth.py              # Token, TokenPayload
│   └── user.py              # UserCreate, UserRead, UserUpdate
└── main.py                  # FastAPI app, CORS, lifespan
alembic/                     # Migration scripts
```

## Adding a new resource

1. Add a model in `app/models/`
2. Import it in `app/models/__init__.py` (so Alembic sees it)
3. Add Pydantic schemas in `app/schemas/`
4. Add an endpoint file in `app/api/v1/endpoints/`
5. Register the router in `app/api/v1/router.py`
6. Generate and apply a migration
