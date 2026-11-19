# Troubleshooting Guide

| Symptom | Cause / fix |
|---------|-------------|
| `access denied (403) … not entitled to the X API` | Your Cisco API Console app lacks that API. Request access for it. |
| `403 Developer Inactive` | Same: the app isn't entitled to that API. |
| Slow responses, then success | Cisco rate limit (403 "Over Qps"); the server retries with 1/2/4 s backoff. |
| `Invalid arguments: …` | The arguments don't match the tool's schema; the message names the field and the allowed values. |
| `Unknown tool: X. It was replaced by "Y"` | 2.x tool name. See [Upgrading to 3.0](Upgrading-to-3.0). |
| No results | Read `hint` in the result. Use base PIDs (`ISR4431`), full series names, and Cisco release formats. |
| HTTP 401 | Missing or wrong `Authorization: Bearer` header (`?token=` isn't accepted). |
| HTTP 403 "Origin not allowed" | Browser client on another host: add its origin to `MCP_ALLOWED_ORIGINS`. |
| Client reports "OAuth / protected resource metadata" failure | There is no OAuth. Configure the client for a bearer token. |
| HTTP 429 | Over `MCP_RATE_LIMIT` requests per minute; wait for `Retry-After` or raise the limit. |
| HTTP 405 on `GET /mcp` | Expected: the server is stateless; use `POST /mcp`. |
| `/sse` returns 404 | Removed in 3.0.0; use Streamable HTTP at `/mcp`. |
| `SUPPORT_API is no longer used` warning | Remove `SUPPORT_API`; all tools are always available. |
| Request timeout in the client | `assess_upgrade` makes several Cisco calls (usually 2–4 s). Raise the client timeout if Cisco is slow. |

Logs: stdio mode logs nothing (stdout is the protocol). In HTTP mode, logs go to the console (`docker logs`). Claude Desktop logs: `~/Library/Logs/Claude/mcp*.log` (macOS), `%APPDATA%\Claude\logs` (Windows).
