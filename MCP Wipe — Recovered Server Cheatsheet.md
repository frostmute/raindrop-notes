# MCP Wipe — Recovered Server Cheatsheet
---
title: "MCP Wipe — Recovered Server Cheatsheet"
author: Nyx 🦞
date: 2026-06-13
tags: [mcp, cheatsheet, reference, server-config]
---

# MCP Server Cheatsheet (recovered from state.db)

This is the **original** `mcp_servers:` block as it existed on
2026-06-11 00:45:59, recovered from session
`20260610_194503_bc4703` ("MCP Server Setup and Configuration")
in `~/.hermes/state.db` messages table. Use this to visually diff
against the current `config.yaml` block.

## Original block

```yaml
mcp_servers:
  anytype:
    command: npx
    args:
      - -y
      - "@anyproto/anytype-mcp"
    env:
      OPENAPI_MCP_HEADERS: '{"Authorization":"Bearer bs9vHj7RbwYq7pk9umuReHmHEsu9ZA+lA9Hshh49h3M=","Anytype-Version":"2025-11-08"}'
  agentmail:
    command: npx
    args:
      - -y
      - "agentmail-mcp"
    env: {}  # env key was present but redacted in dump; real key was AGENTMAIL_API_KEY=am_us_...
  obsidian:
    command: npx
    args:
      - -y
      - "@modelcontextprotocol/server-obsidian"
    env: {}
  tolaria:
    command: npx
    args:
      - -y
      - "@modelcontextprotocol/server-tolaria"
    env: {}
  thebrain:
    command: python
    args:
      - -m
      - "mcp_thebrain"
    env: {}
```

## Per-server detail

### `agentmail` (AgentMail)

- **Source**: optional-skills/email/agentmail/SKILL.md in hermes-agent
  source repo
- **Package**: `agentmail-mcp` (npm) — `npx -y agentmail-mcp` resolves it
- **Env**: `AGENTMAIL_API_KEY: am_us_...<redacted>`
- **Tools exposed (11)**: list_inboxes, get_inbox, create_inbox,
  delete_inbox, list_threads, get_thread, send_message, reply_to_message,
  forward_message, update_message, get_attachment
- **Sign-up**: https://console.agentmail.to
- **Free tier**: 3 inboxes, 3,000 emails/month
- **Note**: original key was `am_us_...b175` (truncated form visible in
  all 2026-06-04+ backups and request dumps)

### `obsidian` (Local REST API)

- **Source**: standard MCP server for Obsidian
- **Package**: `@modelcontextprotocol/server-obsidian` (npm)
- **Env**: `OBSIDIAN_API_KEY: <from Obsidian Local REST API plugin>`
- **Tooling**: full Obsidian vault access via the Local REST API plugin
  by `coddingtonbear` (must be installed in Obsidian)
- **Note**: 4 different keys (PER-VAULT) are possible if Frost uses
  multiple vaults

### `tolaria` (refactoringhq/tolaria)

- **Source**: `refactoringhq/tolaria` GitHub repo
- **Package**: `@modelcontextprotocol/server-tolaria` (npm)
- **Env**: `TOLARIA_API_KEY: <from local Tolaria instance>`
- **Tooling**: bridge to Tolaria's note/clip features

### `thebrain` (TheBrain)

- **Source**: community MCP server
- **Package**: Python module `mcp_thebrain` (run via `python -m mcp_thebrain`)
- **Env**: `THEBRAIN_API_KEY: <from TheBrain account>`
- **Tooling**: bridge to TheBrain's thought graph API
- **Note**: requires Python with `mcp_thebrain` installed in the
  hermes-agent venv (not just any python)

### `anytype` (anyproto/anytype-mcp)

- **Source**: `anyproto/anytype-mcp` GitHub repo
- **Package**: `@anyproto/anytype-mcp` (npm)
- **Env**: `OPENAPI_MCP_HEADERS: JSON with Bearer + Anytype-Version`
- **Tooling**: anyproto REST API for Anytype objects, types, spaces
- **Auth flow**: open Anytype Desktop → Settings → Developer → enable
  API → copy key
- **Note**: bearer is a **single** base64 token, NOT the Anytype account
  password

### `arena` (separate, in plugins/)

- **Path**: `plugins/arena-mcp.yaml` (not in mcp_servers)
- **Source**: `~/Documents/GitHub/arena-mcp/` local repo
- **Entry**: `node /Users/thewytchhaus/Documents/GitHub/arena-mcp/build/index.js`
- **Env**: `ARENA_PAT` from `~/.hermes/.env`
- **Note**: the env var in `.env` is currently `ARENA_PAT="REPLACE_ME"`
  (literal placeholder). Real PAT must be set in `.env`.
- **Sign-up**: https://are.na → Settings → Developers

## Cross-references

- Backup files containing mcp_servers: `~/.hermes/config backups/config.yaml.bak.1780661251428` (most recent, 2026-06-05 07:07, agentmail only)
- Original setup session: `~/.hermes/state.db` session id `20260610_194503_bc4703`
- The wipe session: `~/.hermes/state.db` session id `20260611_213047_b9dc6f`
- The pre-update state snapshot (no mcp_servers — taken before setup): `~/.hermes/state-snapshots/20260611-005713-pre-update/config.yaml`

🦞 — Nyx
