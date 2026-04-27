---
name: access-control
description: The 3-dimensional access control model used across the portal — project access, tag access, and feature flags. Explains how Supabase stores grants, how they flow as request headers to the backend, and how visibility logic (project OR tag match) is enforced. Use whenever building auth-aware features, adding admin UIs for access assignment, debugging "user can't see X," writing the WHERE clause on a `portal` schema view, or designing a new role/persona. Triggers on "access control," "permissions," "user can see," "tag access," "project access," "feature flag," "grants," "Supabase profiles," "user_project_access," "user_tag_access."
---

# Portal access control

Three independent dimensions decide what a user can see and do. They combine, they don't override each other.

## Dimension 1 — Project access

Stored in `user_project_access` (Supabase): `(user_id, project_id)`.

Means: "this user can see all sites that belong to project X."

Use case: external project investor who only has access to one project.

## Dimension 2 — Tag access

Stored in `user_tag_access` (Supabase): `(user_id, tag)`.

Means: "this user can see any site that has tag Y."

Use cases:
- Country manager: `tags = ["malawi"]` → all sites in Malawi, across projects
- Domain user: `tags = ["Water"]` → all water sites
- Global admin: `tags = ["all"]` → everything (wildcard)

## Dimension 3 — Feature flags

Stored in `profiles.features` (Supabase, JSONB).

Means: "this user can use UI feature Z" (e.g. `export`, `admin`, `water`).

Distributed via React context: `FeaturesProvider` → `useFeatures()` hook. Never check feature flags by reading Supabase directly in components.

## Visibility logic — OR, not AND

A user can see a site if:

```
site.project_id ∈ user.projects   OR   site.tags ∩ user.tags ≠ ∅
```

This means a user can pick up visibility from either grant — assigning a project doesn't override a tag, and vice versa.

Wildcard handling:
- `tags = ["all"]` → bypass filtering entirely (global admin)
- `tags = ["-1"]` → both energy and water domains (used for the domain switcher)

## How grants reach the backend

```
Browser → Server Component → src/lib/auth.ts → getAccessGrants()
                                  │
                                  ▼
                          src/lib/api.ts (attaches headers)
                                  │
                                  ▼
                          X-Access-Projects: [...]
                          X-Access-Tags:     [...]
                                  │
                                  ▼
                          FastAPI endpoint
                                  │
                                  ▼
                          Postgres view WHERE clause
```

The backend trusts the headers because the API key (`X-Api-Key`) authenticates the portal as a service. The portal is responsible for resolving the right grants for the logged-in user.

## Backend filtering — every query

Every endpoint that returns site data must filter. Typical pattern in a `portal` schema view:

```sql
WHERE project_id = ANY(:access_projects)
   OR category_ids && :access_tags::text[]
```

Or as a function call (preferred, less repetition):

```sql
WHERE portal.has_site_access(site_id, :access_projects, :access_tags)
```

Admin endpoints (`/portal/admin/*`) intentionally bypass filtering — they're for the access-management UI itself.

## Frontend usage

- `getAccessGrants()` returns `{ projects: string[], tags: string[] }`
- `useFeatures()` returns the user's feature flag map
- Route protection lives in `src/proxy.ts` (middleware)
- Never import Supabase directly outside `src/lib/auth.ts`

## Local dev bypass

Set `DEV_USER_*` env vars in `.env.local` to skip Supabase entirely. See `src/lib/auth.ts`. Use this when the data is mocked (`DATA_SOURCE=local`) and you don't want a real login round-trip.

## Common pitfalls

- **Filtering on the frontend instead of the backend.** Always filter in the API/DB. The frontend can't be trusted, even if the user only sees what they're allowed to.
- **Forgetting tag access on a new endpoint.** If your view only checks `project_id`, country managers will see nothing. Always check both.
- **Treating `["all"]` as a literal tag.** It's a wildcard. Branch on it explicitly.
- **Reading `profiles.features` in a component.** Use `useFeatures()` so the same source is used everywhere and SSR/CSR stay consistent.

## Schema reference

| Table | Columns | Meaning |
|---|---|---|
| `profiles` | `id, display_name, org, features JSONB` | One row per user; created on first login |
| `user_project_access` | `user_id, project_id` | Project-level grants |
| `user_tag_access` | `user_id, tag` | Tag-level grants |

Projects and sites themselves live in **Azure PG (Odoo mirror)**, not Supabase. Only the user→access mapping is in Supabase.
