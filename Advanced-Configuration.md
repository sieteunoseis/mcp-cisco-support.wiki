# Advanced Configuration

## Environment variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `CISCO_CLIENT_ID`, `CISCO_CLIENT_SECRET` | (required) | Cisco API Console app credentials |
| `MCP_BEARER_TOKEN` | random, printed once | Bearer token for HTTP mode |
| `PORT` / `HOST` | `3000` / `127.0.0.1` | HTTP listen address (`0.0.0.0` in Docker) |
| `MCP_ALLOWED_ORIGINS` | localhost only | Extra browser origins allowed to call `/mcp`, comma-separated (`*` for any) |
| `MCP_RATE_LIMIT` | `120` | HTTP requests per minute per client (bearer token, or IP without auth); `0` disables |
| `DISABLE_GCF_FORMAT` | `false` | `true` returns pretty JSON instead of compact GCF text |
| `DANGEROUSLY_OMIT_AUTH` | `false` | Disable HTTP auth (local testing only) |

A `.env` file in the working directory is loaded automatically.

## Cisco API access

Each tool calls one or more Cisco APIs, and your API Console app needs access to each:

| Cisco API | Tools |
|-----------|-------|
| Bug | `bug_get`, `bug_search`, `assess_upgrade` |
| PSIRT openVuln | `psirt_get`, `psirt_search`, `assess_upgrade` |
| EoX | `eox_get`, `device_lookup`, `assess_upgrade` |
| Serial Number to Information | `device_lookup` |
| Product Information | `product_get`, `device_lookup` |
| Software Suggestion | `software_get`, `assess_upgrade` |
| Case | `case_get`, `case_search` |
| RMA | `rma_get` |

Without access, the tool returns "access denied (403) … not entitled to the X API". `device_lookup` and `assess_upgrade` return what they can and list failed sources in `notes` or `errors`.

## Clients

**stdio** (Claude Desktop, Claude Code, Cursor, …):

```json
{ "command": "npx", "args": ["-y", "mcp-cisco-support"],
  "env": { "CISCO_CLIENT_ID": "…", "CISCO_CLIENT_SECRET": "…" } }
```

**HTTP** (remote clients, MCPJam): URL `http://<host>:3000/mcp`, transport **Streamable HTTP**, header `Authorization: Bearer <MCP_BEARER_TOKEN>`. Choose bearer-token auth, not OAuth.

## HTTP mode

- Stateless: each `POST /mcp` is independent (no `Mcp-Session-Id`). `GET`/`DELETE /mcp` return 405.
- Request bodies are limited to 1 MB.
- `/.well-known/*` returns 404 because there is no OAuth.
- `/health` and `/` need no auth.
