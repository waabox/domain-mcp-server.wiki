# Getting Started

## Prerequisites

- Java 21+
- PostgreSQL 15+
- Maven 3.9+
- (Optional) Anthropic API key for Claude enrichment
- (Optional) SSH key for private repositories

## Database Setup

```sql
CREATE DATABASE domain_mcp;
CREATE SCHEMA domain_mcp;
```

Flyway runs migrations automatically on startup.

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `ANTHROPIC_API_KEY` | No | Claude API key. If absent, enrichment is skipped |
| `GIT_SSH_KEY_PATH` | No | Path to SSH private key for cloning private repos |
| `DATABASE_URL` | Yes | PostgreSQL connection URL |
| `SYNC_ENABLED` | No | Enable scheduled sync (`true`/`false`, default: `false`) |
| `SYNC_CRON` | No | Cron expression for sync schedule (default: `0 0 2 * * *`) |
| `MCP_STDIO` | No | Enable MCP stdio server mode (default: `false`) |

## Build & Run

```bash
# Build
mvn clean compile

# Run tests
mvn test

# Run as REST server
mvn spring-boot:run

# Run as MCP stdio server
MCP_STDIO=true mvn spring-boot:run -Dspring-boot.run.profiles=mcp

# Package
mvn package -DskipTests
```

## First Analysis

Once the server is running, analyze a repository:

```bash
curl -X POST "http://localhost:8080/api/projects/analyze" \
  -H "Content-Type: application/json" \
  -d '{"repositoryUrl": "https://github.com/your-org/your-repo.git"}'
```

Response:

```json
{
  "success": true,
  "message": "Analysis completed",
  "projectId": "uuid-here",
  "classCount": 42,
  "methodCount": 156,
  "endpointCount": 18
}
```

## Claude Code Integration

Add to your Claude Code MCP configuration (`~/.claude/settings.json` or project `.mcp.json`):

```json
{
  "mcpServers": {
    "domain-mcp-server": {
      "command": "java",
      "args": ["-jar", "/path/to/domain-mcp-server.jar"],
      "env": {
        "MCP_STDIO": "true",
        "ANTHROPIC_API_KEY": "your-key",
        "DATABASE_URL": "jdbc:postgresql://localhost:5432/domain_mcp"
      }
    }
  }
}
```

## Verify Installation

```bash
# Health check
curl http://localhost:8080/health
# → "up"

# List projects
curl http://localhost:8080/api/projects
```
