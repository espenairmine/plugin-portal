---
name: domain-model
description: The portal's domain entities — sites, projects, tags, KPIs, alerts, installations — and how they map between Odoo source tables, the `portal` schema views, the API response shapes, and the frontend types. Also covers the energy/water domain split. Use when adding fields to a screen or endpoint, designing a new view, naming a column, deciding whether something is a site-level or project-level concept, or debugging mismatches between Odoo data and what shows up in the UI. Triggers on "domain model," "data model," "site," "project," "tag," "KPI," "alert," "installation," "energy vs water," "portal schema," "what fields are on a site."
---

# Portal domain model

## Core entities

```
Project ──< Site ──< Installation
              │
              ├──< Tag (M2M via res_partner_category)
              ├──< KPI (daily, in site_kpi_daily_v)
              └──< Alert (helpdesk_ticket)
```

### Site
Physical solar/water installation. The most-queried entity in the portal.

Source: `dcp_site` (Odoo mirror). 1648 rows.

Key fields: `id, name, lat, lon, stage_id (status), project_id, country_id, region, district, total_kwp, total_kwh, total_kva, functional, last_seen, category_id (tags M2M)`.

### Project
Group of sites under one contract/program.

Source: `project_project`. 93 rows.

Key fields: `id, name, stage_id, project_type, total_kwp, total_kwh, country (via sites), date_start, date, om_sla`.

### Tag
Free-form label attached to sites; used heavily for access control and the energy/water split.

Source: `res_partner_category` (master) + `dcp_site_category_rel` (M2M).

Tags are not strongly typed — anything in the master table is a valid tag. Common ones: country names (`malawi`), domain (`Water`), customer types (`healthcare`), wildcards (`all`).

### KPI
Daily roll-ups per site.

Source: `odoo.site_kpi_daily_v` (existing view).

Fields: `site_id, date, energy_produced_kwh, energy_consumed_kwh, battery_soc_avg, battery_stored_kwh_avg, uptime_pct, project_id, country_id, region`.

### Installation
Vendor hardware tied to a site (Victron, Solis, Deye, Steamaco, Teltonika).

Source: `dcp_installation`.

Fields: `id, site_id, installation_type, external_id, external_link, last_seen, commissioned, dcp_size`.

### Alert / Ticket
Incidents and alarms.

Source: `helpdesk_ticket` (filter `WHERE site_id IS NOT NULL`).

Fields: `id, name, ticket_ref, priority, stage_id, site_id, project_id, create_date, description, kanban_state`.

## `portal` schema views

The API queries these views, never the source tables. Each view is the contract between the data layer and the API.

| View | Purpose |
|---|---|
| `portal.projects_v` | Project list with aggregates (uptime avg, site count, tags) |
| `portal.sites_geo_v` | Sites with lat/lon for the map |
| `portal.site_detail_v` | Single site detail (status, online, latest KPI, battery, installation) |
| `portal.site_kpi_timeseries_v` | Time series for charts (uptime, production, consumption) |
| `portal.site_alerts_v` | Active and recent alerts per site |
| `portal.overview_stats_v` | Precomputed dashboard stats (uptime, online count, CO2, change %) |
| `portal.latest_activity_v` | Recent events feed across all sites |
| `portal.sites_by_consumption_v` | Top sites by 30-day consumption |
| `portal.admin_projects_v` | All projects (no access filter) for admin UI |
| `portal.admin_tags_v` | All tags with site counts for admin UI |

When adding a new screen, prefer creating or extending a view rather than joining in the API. The DB is the right place for joins and aggregations.

## Energy vs Water domains

**Domain = tag.** Projects (and sites) tagged `Water` belong to water; everything else to energy.

Routes are symmetric:

```
/energy/overview      /water/overview
/energy/site/[id]     /water/site/[id]
/energy/projects
/energy/countries
/energy/country/[code]
/energy/search        /water/well/[id]
```

Helper: `portal/src/lib/domain.ts` → `getDomainAccess()` returns `{ energy: bool, water: bool }`.

A user sees the domains their tag access includes. `tags: ["-1"]` = both. The sidebar shows a domain switcher pill when the user has both.

Water-specific data currently comes from a separate `aca-water-api` (long-term may merge into `aca-portal-api`):

- `GET /v2/sites` — sites with wells + components
- `GET /v2/sites/{id}` — single site detail
- `GET /v1/wells/{wellId}/timeseries?parameter=flow|water_level_above_pump`

## Naming gotchas

- Source tables use `lon`, **API responses use `lng`** (rename at view or schema layer)
- Site `status` in API = `stage_id` in source
- Site `online` in API = `last_seen` within 24h (computed in view)
- Site `uptime` in API = latest `uptime_pct` from `site_kpi_daily_v`

## Where to look

- View definitions: `aca-portal-api/.claude/CLAUDE.md` (the schema section)
- Pydantic models: `aca-portal-api/dcp/types.py`
- Frontend types: alongside `portal/src/lib/api.ts`
- Mock data: `portal/src/data/overview.json`, `portal/src/data/sites.json`
