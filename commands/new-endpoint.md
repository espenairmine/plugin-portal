---
description: End-to-end checklist for adding a new portal API endpoint — backend route, Pydantic response, view (if needed), frontend client, demo data, and verification.
---

You are guiding the user through adding a new endpoint to the DIFFER Portal system. This touches both `aca-portal-api` and `portal` repos and must respect the API contract, access control, and demo-data conventions.

Before doing anything, read the relevant skills:
- `api-contract` — the wire format
- `access-control` — the grant headers and filtering
- `demo-data-workflow` — the mock-first rule
- `domain-model` — entity shapes

## Steps

1. **Clarify the endpoint** — ask the user:
   - HTTP method and path (under `/portal/...`)
   - What it returns (response shape)
   - What query params it takes
   - Does it return per-user data (needs grant filtering) or admin data (`/portal/admin/*`, no filter)?

2. **Data layer first** — decide:
   - Does an existing `portal` schema view cover this? If yes, use it.
   - If not, draft a new view definition (SQL) in `aca-portal-api/.claude/CLAUDE.md` and confirm with the user before applying.
   - View must include access filtering (`project_id = ANY(...) OR category_ids && tags`) unless explicitly admin.

3. **Backend** in `aca-portal-api`:
   - Add a Pydantic response model in `dcp/types.py`, inheriting `BaseSchema` (camelCase output)
   - Use `lat` / `lng` for coordinates
   - Add the FastAPI route, depending on `auth.get_api_key`
   - Read `X-Access-Projects` and `X-Access-Tags` and pass them to the view query
   - Async throughout

4. **Frontend client** in `portal`:
   - Add a typed call to `src/lib/api.ts`
   - The function should accept and pass through any query params
   - Return type should mirror the Pydantic model

5. **Demo data** in `portal/src/data/*.json`:
   - Add realistic mock entries matching the new response shape
   - Cover edge cases (empty, long values, offline sites, etc.)
   - This is required, not optional — see `demo-data-workflow` skill

6. **Verify**:
   - `DATA_SOURCE=local npm run dev` — UI works against mocks
   - `DATA_SOURCE=api npm run dev` (with API running) — UI works end-to-end
   - `npm run build` — no type errors
   - `uv run pytest -s` in the API repo

7. **PR**:
   - Two PRs (one per repo) or coordinated via stacked branches
   - Reference each other in the descriptions
   - Both should mention the access-grant filtering applied
