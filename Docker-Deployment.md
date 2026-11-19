# Docker Deployment

Image: `ghcr.io/sieteunoseis/mcp-cisco-support` (`linux/amd64`, `linux/arm64`). Tags: `latest` and `vX.Y.Z`. It runs as a non-root user and starts in HTTP mode on `0.0.0.0:3000`.

```bash
docker run -d --name mcp-cisco-support -p 3000:3000 \
  -e CISCO_CLIENT_ID=… -e CISCO_CLIENT_SECRET=… \
  -e MCP_BEARER_TOKEN=… \
  ghcr.io/sieteunoseis/mcp-cisco-support:v3.0.0
```

```yaml
services:
  mcp-cisco-support:
    image: ghcr.io/sieteunoseis/mcp-cisco-support:v3.0.0
    ports: ["127.0.0.1:3000:3000"]
    environment:
      - CISCO_CLIENT_ID=${CISCO_CLIENT_ID}
      - CISCO_CLIENT_SECRET=${CISCO_CLIENT_SECRET}
      - MCP_BEARER_TOKEN=${MCP_BEARER_TOKEN}
    restart: unless-stopped
```

- Pin a version tag in production; `latest` follows `main`.
- Keep secrets in an `.env` file or a secret store, not in the compose file.
- Health check: `GET /health` (built into the image).
- Stateless, so you can run several replicas behind a load balancer.
- stdio inside Docker: `docker run -i --rm -e … ghcr.io/sieteunoseis/mcp-cisco-support:v3.0.0 --stdio`.
