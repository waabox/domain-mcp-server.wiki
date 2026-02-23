# Configuration Reference

## Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `ANTHROPIC_API_KEY` | No | (empty) | Claude API key. Enrichment is skipped if absent |
| `GIT_SSH_KEY_PATH` | No | (empty) | Path to SSH private key for cloning private repos |
| `DATABASE_URL` | Yes | `jdbc:postgresql://localhost:5432/domain_mcp` | PostgreSQL JDBC URL |
| `APP_URL` | No | `http://localhost:8080` | Application base URL |
| `SYNC_ENABLED` | No | `false` | Enable scheduled project sync |
| `SYNC_CRON` | No | `0 0 2 * * *` | Cron expression (default: 2 AM daily) |
| `MCP_STDIO` | No | `false` | Enable MCP stdio server (disables web server) |

## Application Properties

Full configuration in `application.yml`:

```yaml
server:
  port: 8080

app:
  url: ${APP_URL:http://localhost:8080}

spring:
  datasource:
    url: ${DATABASE_URL:jdbc:postgresql://localhost:5432/domain_mcp}
    hikari:
      maximum-pool-size: 10
      minimum-idle: 2
  flyway:
    enabled: true
    schemas: domain_mcp

claude:
  api-key: ${ANTHROPIC_API_KEY:}
  model: claude-sonnet-4-20250514
  max-tokens: 4096

git:
  ssh-key-path: ${GIT_SSH_KEY_PATH:}
  clone-base-path: /tmp/domain-mcp-repos
  timeout-seconds: 300

sync:
  enabled: ${SYNC_ENABLED:false}
  cron: ${SYNC_CRON:0 0 2 * * *}

mcp:
  server:
    stdio: ${MCP_STDIO:false}
```

## Profiles

### Default Profile

Runs as an HTTP REST server on port 8080.

### MCP Profile (`application-mcp.yml`)

Activated with `--spring.profiles.active=mcp` or `MCP_STDIO=true`.

Configures the application to run as an MCP stdio server, communicating via JSON-RPC over stdin/stdout. The web server is disabled in this mode.

## Connection Pool

HikariCP is used with:
- `maximum-pool-size: 10` — Max concurrent database connections
- `minimum-idle: 2` — Minimum idle connections maintained

## Claude API Configuration

| Property | Default | Description |
|----------|---------|-------------|
| `claude.api-key` | (empty) | API key. If empty, enrichment is skipped |
| `claude.model` | `claude-sonnet-4-20250514` | Model used for enrichment |
| `claude.max-tokens` | `4096` | Max tokens per Claude request |

## Git Configuration

| Property | Default | Description |
|----------|---------|-------------|
| `git.ssh-key-path` | (empty) | SSH key for private repos |
| `git.clone-base-path` | `/tmp/domain-mcp-repos` | Temporary clone directory |
| `git.timeout-seconds` | `300` | Clone timeout (5 minutes) |

## Analysis Tuning

These are compile-time constants in `CodeContextService`:

| Constant | Value | Description |
|----------|-------|-------------|
| `BATCH_SIZE` | 20 | Classes per Claude batch |
| `MAX_CONCURRENT_CLAUDE_REQUESTS` | 5 | Concurrent API calls |
| `README_MAX_LENGTH` | 10240 | Max README bytes for description |
