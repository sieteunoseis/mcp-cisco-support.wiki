# Development Guide

```bash
git clone https://github.com/sieteunoseis/mcp-cisco-support.git && cd mcp-cisco-support
npm ci
npm test            # unit, protocol (SDK client in memory) and HTTP tests
npm run build       # dist/index.js
npm run dev         # stdio, auto-reload; npm run dev:http for HTTP
```

- **SDK:** MCP TypeScript SDK v2 (`@modelcontextprotocol/server`, `@modelcontextprotocol/node`): low-level `Server` with method-string handlers, `serveStdio` for stdio, `createMcpHandler` for HTTP. Tests use `@modelcontextprotocol/client` (in-memory for 2025-era, a 2026-07-28-pinned client through the handler).
- **Layout:** `src/tools/` holds the 12 tools (schemas, handlers, output shaping), `src/apis/` the Cisco API clients, `src/http-server.ts` the HTTP transport, and `src/ui/` the MCP Apps view. See [CLAUDE.md](https://github.com/sieteunoseis/mcp-cisco-support/blob/main/CLAUDE.md).
- **Fixtures:** tests run against responses recorded from the live Cisco APIs (`tests/fixtures/cisco`). When you add or change an endpoint, record a real response, scrub customer data, and trim lists.
- **Verify live:** Cisco's WADL/OpenAPI files and docs aren't always right (for example the gateway rejects `%2F`, and "no data" comes back as a 404). Check endpoints with real calls.
- **Integration tests:** `RUN_INTEGRATION=1 CISCO_CLIENT_ID=… CISCO_CLIENT_SECRET=… npm test`.
- **CI:** type check, tests and build on Node 20 and 22 for every PR and push. The Docker image is built only after CI passes.
- **Release:**
  1. Bump `package.json` and the CHANGELOG.
  2. Publish a GitHub Release `vX.Y.Z`; the workflow stages the npm publish through trusted publishing.
  3. Approve the staged version on npmjs.com with 2FA, or with `npx npm@11 stage approve <id>`.
