# MCP Resources

Read-only views over the tools, for clients that let you attach context. Each returns the same JSON as the tool.

| URI | Same as |
|-----|---------|
| `cisco://bugs/{bug_id}` | `bug_get` |
| `cisco://products/{product_id}` | `product_get` |
| `cisco://security/advisories/{advisory_id}` | `psirt_get` (advisory ID) |
| `cisco://security/cve/{cve_id}` | `psirt_get` (CVE) |
| `cisco://security/advisories/recent` | `psirt_search` latest 20 |
| `cisco://security/advisories/critical` | `psirt_search` severity critical |

Unknown URIs return error `-32602`. The MCP Apps view is served at `ui://mcp-cisco-support/results.html` (see [MCP Apps](MCP-Apps)).
