# Security Guide

- **stdio:** no network listener; the client process owns the credentials.
- **HTTP:** requires `Authorization: Bearer <token>`, compared in constant time. Tokens in the URL (`?token=`) are rejected. Set `MCP_BEARER_TOKEN` (for example `openssl rand -hex 32`); if it's unset, a random token is generated and printed once.
- **Binding:** listens on `127.0.0.1` by default. Set `HOST=0.0.0.0` only behind a firewall or reverse proxy (the Docker image does this; publish the port deliberately).
- **Rate limiting:** `MCP_RATE_LIMIT` requests per minute per client (default 120), keyed by a hash of the bearer token. Over the limit: 429 with `Retry-After`. Limits are per process.
- **Browser origins:** requests with an `Origin` header other than localhost get 403 unless listed in `MCP_ALLOWED_ORIGINS` (DNS-rebinding protection).
- **Logs:** the access log omits query strings; tool-call arguments are logged with secret-like and long values redacted.
- **Read-only:** every tool only reads from Cisco (`readOnlyHint`).
- **Untrusted text:** bug descriptions, case notes and advisories come from Cisco and are returned to the model as data.
- **OAuth:** not supported. Put the server behind a reverse proxy that handles sign-in, or follow [#14](https://github.com/sieteunoseis/mcp-cisco-support/issues/14) (external IdP token validation).
- **Supply chain:** npm releases carry provenance and are published through npm trusted publishing with a 2FA-approved staging step. GitHub Actions are pinned to commit SHAs.
