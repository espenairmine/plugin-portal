---
name: demo-data-workflow
description: The mock-first development pattern that lets the frontend and backend devs unblock each other. Explains the `DATA_SOURCE` toggle, where mock JSON lives, when to update it, and the rule that every API or UI change touching data requires a demo-data update in the same PR. Use when adding or changing an endpoint, adding fields to a UI component, deciding whether to build against the real API or mocks, debugging "the UI shows nothing locally," or reviewing a PR for completeness. Triggers on "demo data," "mock data," "DATA_SOURCE," "src/data," "local mode," "develop without backend," "JSON fixtures."
---

# Demo-data-first workflow

Two devs working in parallel on frontend and backend can't always wait for each other. The portal is built so either side can move independently.

## The toggle

`portal` reads from one of two sources, controlled by `DATA_SOURCE`:

| Value | Source | Use when |
|---|---|---|
| `local` (default) | `portal/src/data/*.json` | Day-to-day frontend dev, demos, design review |
| `api` | FastAPI backend (`PORTAL_API_URL` + `PORTAL_API_TOKEN`) | Integration testing, staging, prod |

The toggle lives in `portal/src/lib/api.ts`. Components **never** import JSON directly — they always go through the api wrapper, so flipping the env var transparently switches sources.

## The rule

> **Every change that touches data must update demo data in the same PR.**

This applies in both directions:

- **Backend dev** adds or changes an endpoint → update `portal/src/data/*.json` so the frontend can render against it without the API
- **Frontend dev** adds a UI feature that needs new fields → update `portal/src/data/*.json` first (or alongside the component) so the component has something to render

Without this discipline the toggle stops working — either the local mode lags reality, or the frontend can't develop until the API is live.

## Quality bar for mock data

- **Realistic.** Plausible names, values, ranges. Not `"TODO"`, not `"Lorem ipsum"`, not `123`.
- **Representative.** Cover the edge cases the UI must handle — empty states, very long names, sites with zero alerts, sites that are offline, tag combinations.
- **Internally consistent.** A site referenced by `project_id` should match a project that exists in the same dataset.

Treat mock data like fixtures — they double as the "what does this screen look like with real data?" reference.

## Where mock data lives

```
portal/src/data/
  overview.json   — dashboard view (stats, projects, activity, consumption)
  sites.json      — site detail and map data
  …               — add files as new screens demand them
```

Keep one file per top-level screen or feature area. Don't pile everything into one mega JSON.

## When the API is ahead of the mock

If the backend has shipped a new endpoint and the mock isn't updated yet, the frontend dev should:

1. Update the mock to match the new shape (use the OpenAPI spec or the Pydantic model in `dcp/types.py` as the source of truth)
2. Then build the UI against `DATA_SOURCE=local`
3. Switch to `DATA_SOURCE=api` to verify

## When the mock is ahead of the API

If the frontend dev has built against a mock for a feature the backend hasn't implemented:

1. The mock JSON shape **is** the contract — backend dev implements to match
2. If the mock shape is wrong (wrong naming, missing access filter, etc.), backend dev pushes back and both update together
3. Update the Pydantic model in `dcp/types.py` and the mock together so they don't drift

## Anti-patterns

- Hardcoding placeholder values inside components — always go through the api wrapper
- `"name": "TODO"` or `"value": 0` mock entries — these mask UI bugs
- Mock data that doesn't match the API's snake_case→camelCase output — see the `api-contract` skill
- Skipping the mock update because "it's a small change" — small changes accumulate into a broken local mode

## Quick check before opening a PR

- [ ] Did this change touch the API response shape? → Mock JSON updated
- [ ] Did this change add a new field to a component? → Mock JSON has that field
- [ ] Does the mock data match the camelCase + lat/lng conventions?
- [ ] Does `npm run dev` with `DATA_SOURCE=local` render the new feature?
