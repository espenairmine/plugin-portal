# plugin-portal — Claude plugin

Shared Claude knowledge and workflows for the **DIFFER Portal** system.

Loaded into Claude sessions across both portal repos:

- `portal` — Next.js 14 frontend (Vercel)
- `aca-portal-api` — FastAPI backend (Azure Container Apps)

## Mental model

| Where | What lives there |
|---|---|
| `portal/.claude/CLAUDE.md` | Frontend-only conventions: Tailwind, components, routing, auth client, mock data files |
| `aca-portal-api/.claude/CLAUDE.md` | Backend-only conventions: dcp_python, Pydantic, async SQL, Azure Container Apps |
| **This plugin (skills)** | **Cross-cutting:** system topology, API contract, access control model, domain model, demo-data workflow |

The split keeps each repo's `CLAUDE.md` short and focused on "how do I write code in this repo," while skills here answer "how does the system work as a whole."

## What's inside

### Skills (auto-load when relevant)

- **portal-architecture** — system topology, two-repo split, deploy targets, environments
- **api-contract** — HTTP boundary: routes, headers, naming (camelCase, lat/lng), error shape
- **access-control** — the 3-dimensional access model (projects + tags + features) and how headers flow
- **domain-model** — sites, projects, tags, KPIs, alerts; energy vs water domains
- **demo-data-workflow** — mock-first development, when to update `portal/src/data/*.json`

### Commands

- `/new-endpoint` — checklist for adding a new portal API endpoint end-to-end
- `/sync-secrets` — refresher on the Key Vault → `dcli` → Vercel flow

## Install

The plugin is installed once per dev machine and used by Claude sessions in both repos.

```bash
# from the portal/ parent (where this plugin lives alongside the two repos)
claude plugin install ./plugin-portal
```

After install, both repos' `CLAUDE.md` files reference these skills with a one-liner:

```
For cross-cutting topics (API contract, access control, domain model, demo-data workflow),
see the `plugin-portal` plugin skills.
```

## Updating

Treat this plugin like any other repo:

1. Branch, edit a skill, PR, merge.
2. The other dev pulls and re-runs install (or uses a watcher if configured).
3. Skill changes take effect in the next Claude session.

When a topic stops being cross-cutting — e.g. a convention only applies to the frontend — move it into that repo's `CLAUDE.md` and delete it here. Skills should earn their place.

## Conventions for adding skills

1. **Description matters.** It's how Claude decides whether to load the skill. Include trigger phrases ("API contract," "access grants," "demo data") naturally.
2. **Don't duplicate `CLAUDE.md`.** Skills should consolidate the genuinely shared parts, not mirror everything.
3. **Keep skills focused.** One topic per skill. If a skill grows past ~150 lines, split it.
4. **Reference, don't repeat.** Link to source files in the repos rather than copying code blocks.
