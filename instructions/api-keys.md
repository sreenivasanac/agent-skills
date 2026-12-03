# API keys

Part of my agent instructions (`~/.agents/AGENTS.md`). Read this before: creating, storing, rotating or being given an API key.

Agent-created keys: agents may create project API keys themselves for providers with a management API, using the admin credentials in `~/.agents/secrets.env` (chmod 600, never committed, never printed):
- OpenAI: `OPENAI_ADMIN_KEY` → create a project service account, then a scoped key with an expiration: `POST https://api.openai.com/v1/organization/projects/{project_id}/service_accounts` and `.../service_accounts/{id}/api_keys`.
- xAI (Grok): `XAI_MANAGEMENT_KEY` + `XAI_TEAM_ID` → `POST https://management-api.x.ai/auth/teams/{teamId}/api-keys` with `name`, `acls` (narrowest endpoints/models), and `expireTime`.
- Providers with no key-creation API: ask me to create the key in their console.

Rules:
- Before creating a key, say so in chat (provider, name, scopes/ACLs, expiry) and wait for my OK. If my message already asked for the key, create it and inform me in the same reply.
- Name keys `<project>-<purpose>-<yyyymmdd>`. Narrowest scopes that work. Expiry ≤ 90 days where the API supports it; where it doesn't, note the date and rotate at 90 days.
- Put the new key straight into the project's `.env` (never in chat, code, or git) and append a row to `~/.agents/key-ledger.md`.
- Revoke the key you replaced, and any key that leaks.

Keys in general:
- When reading a config or env file, print key names only, never values.
- A key I paste in chat goes straight into the project's `.env` (chmod 600) or the tool's own credential store, with a row in `~/.agents/key-ledger.md`. Use it, don't repeat it, and tell me once that it is now in the transcript.
- MCP server keys live in a password manager vault (`<vault>`). Configs reference them through a small wrapper (`<vault-wrapper>`) that reads the vault at launch, never as a raw key.
