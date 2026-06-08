# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**Imobilis** — enterprise real-estate platform for the Republic of Moldova (later România / EU). Greenfield project. Audiences: buyers, renters, owners, agents, agencies, developers. Targets: hundreds of thousands of users, millions of listings, 99.9% availability, top-tier Google SEO.

The full product brief lives in [docs/SPEC.md](docs/SPEC.md) (Romanian). When a request conflicts with the spec, surface it rather than silently diverging.

## Architecture (agreed decisions)

Polyglot system, runs entirely in Docker on Windows Server 2025. Three deployable surfaces plus shared infrastructure:

| Surface | Tech | Role |
|---|---|---|
| `backend/` | ASP.NET Core (.NET 9 LTS), C# | Core API — listings, users, auth, messaging, admin. **Modular monolith first**, split to microservices only when a module's scaling/ownership demands it. |
| `ai-services/` | Python 3.12 + FastAPI | Anti-fraud scoring, listing ranking, image analysis, recommendations. Called by the .NET backend over HTTP; never talks to clients directly. |
| `frontend/` | Next.js + TypeScript + React | SSR web app (SEO-critical). PWA in Phase 1; native Android/iOS in Phase 2. |

**Shared infrastructure (containers):** PostgreSQL (primary store, PostGIS for geo), Redis (cache + sessions + SignalR backplane), OpenSearch (listing search/autocomplete/filters), MinIO (S3-compatible media: photos, video, docs).

**Cross-cutting:** EF Core ORM (raw SQL allowed for hot paths), ASP.NET Identity + JWT + OAuth2/OIDC (Google/Facebook/Apple/MPass-ready), SignalR for realtime chat & notifications, Leaflet + OpenStreetMap for maps, Serilog + OpenTelemetry → Prometheus + Grafana for observability.

### Why the boundaries matter (read multiple files to grok)
- **AI is a separate service, not a library.** The .NET backend owns all business logic and persistence. `ai-services` are stateless scorers — given an input, return a score/ranking. Do not put DB writes or auth in the Python services.
- **OpenSearch is a read-side projection, not the source of truth.** Listings are written to PostgreSQL, then indexed into OpenSearch. Search queries hit OpenSearch; detail/edit hits PostgreSQL. Keep the indexer logic in one place in the backend.
- **MinIO holds bytes, PostgreSQL holds references.** Media metadata (URLs, ownership, order) lives in PostgreSQL; the files live in MinIO.
- **SEO is a backend+frontend contract.** SSR, dynamic meta tags, XML sitemap, OpenGraph, Schema.org structured data, and SEO-friendly URLs are non-negotiable. A change to listing URL structure touches both surfaces.

## Backend layering (.NET)

Clean-architecture style within the modular monolith:
- `Imobilis.Domain` — entities, value objects, domain rules. No framework dependencies.
- `Imobilis.Application` — use cases, DTOs, interfaces (ports). Depends only on Domain.
- `Imobilis.Infrastructure` — EF Core, OpenSearch, Redis, MinIO, external integrations (adapters).
- `Imobilis.Api` — HTTP/SignalR entrypoint, DI wiring, auth, composition root.

Dependencies point inward only (Api → Infrastructure → Application → Domain). New persistence/integration code goes in Infrastructure behind an Application interface — do not reference EF Core from Application or Domain.

## Common commands

> Scaffolding is in progress; commands below are the intended interface. Check whether the target project exists before running.

```powershell
# Full local stack (Postgres, Redis, OpenSearch, MinIO, backend, ai, frontend)
# --env-file is required: the .env lives at repo root, but Compose otherwise looks for it
# next to the compose file (infra/). Without it, ${POSTGRES_PASSWORD} etc. resolve empty.
docker compose --env-file .env -f infra/docker-compose.yml up -d --build

# Backend (.NET) — run from backend/
dotnet restore
dotnet build
dotnet run --project src/Imobilis.Api
dotnet test                                    # all tests
dotnet test --filter "FullyQualifiedName~ListingTests"   # single test class
dotnet ef migrations add <Name> --project src/Imobilis.Infrastructure --startup-project src/Imobilis.Api
dotnet ef database update --startup-project src/Imobilis.Api

# AI services (Python) — run from ai-services/
pip install -r requirements.txt
uvicorn app.main:app --reload
pytest                                         # all tests
pytest tests/test_antifraud.py::test_name      # single test

# Frontend (Next.js) — run from frontend/
npm install
npm run dev
npm run build
npm run lint
npm test
```

## Conventions

- **Money & areas** are domain-critical: store amounts as integer minor units (bani) with explicit currency; never float. Area in m² as decimal.
- **Geo:** store coordinates in PostGIS `geography(Point,4326)`; radius/bbox search runs in PostgreSQL or OpenSearch geo-queries, not in app code.
- **Localization:** UI strings are Romanian-first; keep user-facing copy out of code (resource files / i18n). Identifiers, code comments, commit messages in English.
- **API:** REST under `/api/v1`, versioned. SignalR hubs under `/hubs`. AI service calls go through an Application-layer client interface so they're mockable in tests.
- **Migrations are forward-only and reviewed** — they touch the source of truth.

## Phasing

MVP uses Docker Compose; Kubernetes is deferred to a later enterprise phase. Build vertical slices (full stack per feature) rather than horizontal layers, so each increment is demoable and SEO-testable end to end.
