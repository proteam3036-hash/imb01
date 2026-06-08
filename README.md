# Imobilis

Enterprise real-estate platform for the Republic of Moldova (later România / EU).

Polyglot, fully containerized: **ASP.NET Core (.NET 9)** core API, **Python/FastAPI** AI services, **Next.js/TypeScript** SSR frontend, backed by **PostgreSQL + PostGIS**, **Redis**, **OpenSearch**, and **MinIO**.

See [docs/SPEC.md](docs/SPEC.md) for the product brief and [CLAUDE.md](CLAUDE.md) for the architecture and developer commands.

## Repository layout

```
backend/       ASP.NET Core solution (Domain / Application / Infrastructure / Api)
ai-services/   Python FastAPI services (anti-fraud, ranking, image analysis)
frontend/      Next.js + TypeScript web app (SSR / PWA)
infra/         docker-compose, container & ops config
docs/          specification and design docs
```

## Quick start (local dev)

```powershell
# 1. Create your local env file (once)
Copy-Item .env.example .env

# 2. Bring up the whole stack: infra + backend API (auto-migrates on first boot)
#    --env-file is required because the .env lives at the repo root, not next to the compose file.
docker compose --env-file .env -f infra/docker-compose.yml up -d --build

# 3. Smoke-test
#    GET  http://localhost:8080/health
#    GET  http://localhost:8080/api/v1/listings
#    POST http://localhost:8080/api/v1/listings   (see docs/SPEC.md for the model)
```

## Status

🚧 Greenfield — foundation in progress. Building vertical slices (full-stack per feature) starting from the MVP.
