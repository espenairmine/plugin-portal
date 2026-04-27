---
name: portal-architecture
description: System-level overview of the DIFFER Portal — how the frontend (`portal`) and backend (`aca-portal-api`) repos fit together, deployment topology, environments, and data flow. Use whenever a question or change spans both repos, when designing a new feature end-to-end, when explaining the system to a new developer, or when reasoning about where a piece of logic should live ("does this go in the API, the portal, or the DB view?"). Triggers on "portal architecture," "system overview," "how the portal works," "where should this live," "frontend and backend," "Azure setup."
---

# DIFFER Portal — system architecture

## Two-repo split

| Repo | Role | Stack | Hosting |
|---|---|---|---|
| `portal` | Customer-facing UI | Next.js 14 (App Router), Tailwind, Recharts, React-Leaflet | Vercel |
| `aca-portal-api` | Data API | FastAPI (via `dcp_python`), Pydantic v2 | Azure Container Apps (North Europe) |

They communicate over HTTPS using a shared API contract — see the `api-contract` skill.

## Data flow

```
Odoo / vendor telemetry / KPIs
            │
            ▼
   Azure PostgreSQL (`portal` schema)
            │
            ▼
   FastAPI (aca-portal-api)
            │  HTTPS, X-Api-Key, X-Access-* headers
            ▼
   Next.js (portal) — Server Components call src/lib/api.ts
            │
            ▼
   Browser
```

The portal **never** connects to Postgres directly. All data goes through the API. This keeps access control and the data shape in one place.

## Why a separate API repo

- Reuses `dcp_python` patterns shared across DCP services (auth, logging, Service Bus via Dapr)
- Independent deploy cadence — backend can ship without a Vercel deploy and vice versa
- Lets the data layer evolve (views, schemas, sources) without touching the frontend
- Future merge with `aca-water-api` is on the table; current split mirrors existing repos

## Environments

| Env | Frontend | Backend | Branch |
|---|---|---|---|
| Production | `portal.dcp.solar` (Vercel) | ACA prod app | `main` |
| Dev/staging | `portal-dev.dcp.solar` (Vercel) | ACA dev app | `dev` (or preview) |

DNS for `dcp.solar` is on domeneshop.no. Custom domains attached on Vercel.

## Where logic lives

When deciding where to put new behavior, prefer this order:

1. **Postgres view** (`portal` schema) — for aggregations, joins, access filtering
2. **FastAPI endpoint** — for orchestration, validation, response shaping (Pydantic)
3. **Frontend (`src/lib/`)** — for view-specific transformations, formatting
4. **Component** — only for presentation

Pushing logic down (DB → API → frontend) tends to make access control simpler and reduces round-trips. Avoid putting filtering logic in the frontend that the backend should enforce.

## Two-domain product (Energy + Water)

Single codebase, two domains served from symmetric route prefixes:

- `/energy/...`
- `/water/...`

Domain = tag. Sites tagged `Water` belong to water; everything else is energy. A user's tag access dictates which domains they see. See the `access-control` and `domain-model` skills.

Water data is currently served by a separate `aca-water-api`; long-term it may merge into `aca-portal-api`.

## Useful entry points when exploring

- `portal/src/lib/api.ts` — the typed fetch wrapper, the single place all data calls go through
- `portal/src/lib/auth.ts` — auth abstraction; never import Supabase directly in app code
- `aca-portal-api/dcp/app.py` — FastAPI scaffold (uses `dcp_python.fastapi`)
- `aca-portal-api/dcp/types.py` — Pydantic response models (single source of API shape truth)
- `aca-portal-api/.claude/CLAUDE.md` — view definitions for the `portal` schema
