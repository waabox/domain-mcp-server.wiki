# Domain MCP Server

Analyzes git repositories using JGit and Claude API to extract business context (classes, methods, endpoints) for **Datadog stack trace correlation**.

Built with Java 21, Spring Boot 3.3.6, PostgreSQL + JDBI3, and the Model Context Protocol (MCP).

---

## Quick Links

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Installation, configuration, and first run |
| [Architecture](Architecture) | System design, layers, and packages |
| [Domain Model](Domain-Model) | Entities, value objects, and lifecycle |
| [REST API](REST-API) | HTTP endpoints reference |
| [MCP Tools](MCP-Tools) | MCP protocol tools for Claude Code integration |
| [Analysis Pipeline](Analysis-Pipeline) | How repositories are analyzed (static + Claude enrichment) |
| [Multi-Language Support](Multi-Language-Support) | Java, TypeScript, and Go parsers |
| [Project Graph](Project-Graph) | In-memory dependency graph and DSL queries |
| [Incremental Sync](Incremental-Sync) | Scheduled synchronization and delta detection |
| [Database Schema](Database-Schema) | Tables, indexes, and migrations |
| [Datadog Correlation](Datadog-Correlation) | Stack trace correlation workflow |
| [Configuration Reference](Configuration-Reference) | All environment variables and settings |

---

## What It Does

```
Git Repository ──► Static Parsing ──► Claude Enrichment ──────────► PostgreSQL
                   (JGit + AST)       (business context)    (classes, methods, endpoints)
                                                                        │
                                                                        ▼
                                                              MCP Tools - REST API
                                                                        │
                                                                        ▼
                                                               Datadog Stack Trace
                                                                   Correlation
```

1. **Clone & Parse** — Clones repositories via JGit and statically extracts classes, methods, dependencies, and HTTP endpoints using language-specific parsers.
2. **Enrich** — Sends source code to Claude API to generate business descriptions and logic summaries.
3. **Serve** — Exposes context via REST API and MCP tools for real-time Datadog error correlation.
4. **Sync** — Incrementally updates analysis when repositories change, enriching only modified code.

## Supported Languages

- **Java** — Full AST parsing via JavaParser (Spring Boot annotations)
- **TypeScript / JavaScript** — Regex-based parsing (NestJS, Express)
- **Go** — External analyzer binary using `go/ast`
