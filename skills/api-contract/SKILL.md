---
name: api-contract
description: HTTP contract between the portal frontend and the aca-portal-api backend — routes, authentication header, access-grant headers, naming convention (camelCase at the wire, snake_case in Python), coordinate naming (lat/lng), and error shape. Use whenever adding or changing an endpoint, defining a Pydantic response model, writing an `api.ts` client call, debugging a request that fails between portal and API, or reviewing a PR that touches the HTTP boundary. Triggers on "API contract," "endpoint shape," "response model," "camelCase," "X-Api-Key," "X-Access-Projects," "X-Access-Tags," "API headers."
---

# Portal ⇄ API HTTP contract

This is the boundary between `portal` (Next.js) and `aca-portal-api` (FastAPI). Both repos must agree on what travels over the wire.

## Routes

All endpoints live under `/portal/`. Examples:

- `GET /portal/overview`
- `GET /portal/projects`
- `GET /portal/sites/{id}`
- `GET /portal/sites/{id}/timeseries?metric=...&range=...`
- `GET /portal/sites/{id}/alerts`
- `GET /portal/sites/geo`
- `GET /portal/admin/projects`
- `GET /portal/admin/tags`

Admin routes (`/portal/admin/*`) bypass access-grant filtering — they're for the access-management UI and should be guarded by feature flag on the frontend.

## Authentication

Every request from the portal carries:

```
X-Api-Key: <PORTAL_API_TOKEN>
```

The backend validates this via `dcp_python`'s `get_app_auth()` / `Depends(auth.get_api_key)`. No JWT or per-user backend auth — user identity is conveyed only as access grants (below).

## Access grants (request-scoped authorization)

The portal's auth layer (`src/lib/auth.ts`) resolves the user's grants and the API client (`src/lib/api.ts`) attaches them to every request:

```
X-Access-Projects: ["hf-malawi-1","ke-coast-2"]   # JSON array of project IDs
X-Access-Tags:     ["malawi","healthcare"]        # JSON array of tag names
```

The backend **must** filter every query by these. A site is visible if its `project_id` is in `X-Access-Projects` OR any of its tags are in `X-Access-Tags`. See the `access-control` skill for the full model.

The wildcard `["all"]` in tags = global admin (sees everything). Backend should short-circuit filtering when this is present.

## Naming convention — camelCase at the wire

Python internals stay snake_case. JSON responses are camelCase. Use the shared base schema:

```python
from pydantic import BaseModel, ConfigDict
from pydantic.alias_generators import to_camel

class BaseSchema(BaseModel):
    model_config = ConfigDict(
        alias_generator=to_camel,
        populate_by_name=True,
    )
```

All response models inherit from `BaseSchema`. **Never** define `alias` manually on individual fields.

**Do not:**
- Return snake_case JSON from any endpoint consumed by the portal
- Transform keys client-side with a JS utility
- Mix conventions across routes

## Coordinate naming — `lat` / `lng`

Coordinate fields on API-facing schemas are always `lat` and `lng`. Not `lon`, not `longitude`. This matches Google Maps, Mapbox, and Leaflet SDKs and avoids remapping in the frontend.

Source tables in Postgres still use `lon` — the rename happens at the view or schema layer.

## Error shape

FastAPI's default `{ "detail": "..." }` is fine for now. If you find yourself needing structured errors (codes, fields), introduce them as a deliberate decision and update both repos plus this skill.

HTTP status codes:

- `400` — bad input (validation, malformed query)
- `401` — bad/missing `X-Api-Key`
- `403` — valid key but the requested resource isn't in the user's grants
- `404` — resource doesn't exist (use sparingly — prefer `403` if grants are the reason it's invisible)
- `5xx` — backend issue, surface to user as a generic error

## Adding a new endpoint — checklist

1. Define the response shape as a `BaseSchema` subclass in `aca-portal-api/dcp/types.py`
2. Add the FastAPI route under `/portal/...`, applying access-grant filtering
3. Add a typed call to `portal/src/lib/api.ts`
4. **Update demo data** in `portal/src/data/*.json` — see the `demo-data-workflow` skill
5. Build the UI against `DATA_SOURCE=local` first, switch to `DATA_SOURCE=api` to verify

## Source-of-truth files

- Frontend client: `portal/src/lib/api.ts`
- Backend response models: `aca-portal-api/dcp/types.py`
- Backend routes: `aca-portal-api/dcp/` (FastAPI app)
