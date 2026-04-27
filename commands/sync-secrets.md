---
description: Refresher on the Azure Key Vault → dcli → .env.local flow, plus how to mirror secrets to Vercel.
---

You are helping the user manage portal secrets. The source of truth is Azure Key Vault (via `dcli`); local dev pulls from it; Vercel mirrors it manually.

## Local dev — pull secrets to .env.local

```bash
dcli upsert_local_secrets
```

This fetches all `portal-*` secrets from Key Vault and writes them to `.env.local`, **stripping the `portal-` prefix** (e.g. `portal-supabase-url` → `SUPABASE_URL`).

Never commit `.env.local`. It's in `.gitignore`.

## Adding a new secret

1. Add to Key Vault: name it `portal-<name>` (lowercase, hyphenated)
2. Run `dcli upsert_local_secrets` — both devs do this to refresh their `.env.local`
3. Mirror to Vercel manually:
   ```bash
   vercel env add <UPPERCASE_NAME> production
   vercel env add <UPPERCASE_NAME> preview
   vercel env add <UPPERCASE_NAME> development
   ```
   (or via the Vercel dashboard)
4. Repeat for both Vercel projects (production and dev/staging)

## Secret naming convention

| Layer | Format | Example |
|---|---|---|
| Key Vault | `portal-<lower-hyphen>` | `portal-supabase-url` |
| `.env.local` and Vercel | `<UPPER_SNAKE>` | `SUPABASE_URL` |

## Backend secrets

The API uses a different prefix in its own Key Vault and a different mirror flow — that's handled by `dcp_python` config in `aca-portal-api`. Don't mix portal secrets with backend secrets.

## When to ask the user before making changes

- Adding a secret that wasn't in the conversation context — confirm name and where it should live
- Anything that would touch production Vercel env — confirm before running
- Rotating a token — confirm with the user that downstream consumers are ready

## Common pitfalls

- Forgetting to update Vercel after adding a Key Vault secret — local works, deploy breaks
- Adding the secret only to one Vercel environment (e.g. preview only) — production deploy fails
- Accidentally committing `.env.local` — check `.gitignore`
- Using `NEXT_PUBLIC_*` for a secret that should not be exposed to the browser — only public values get that prefix
