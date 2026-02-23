# Domain MCP Server

Analyzes git repositories to build an **in-memory domain graph** representing the complete structure of your project: classes, methods, dependencies, HTTP endpoints, and business context.

The graph is queryable via **MCP** (Model Context Protocol) and **REST API**, allowing any AI agent to instantly understand your codebase.

It also integrates with [datadog-mcp-server](https://github.com/waabox/datadog-mcp-server) to correlate Datadog stack traces with business context from the graph.

---

## Quick Links

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Installation, configuration, and first run |
| [Architecture](Architecture) | System design, layers, and packages |
| [Project Graph](Project-Graph) | The in-memory graph: structure, operations, and query DSL |
| [Domain Model](Domain-Model) | Entities, value objects, and lifecycle |
| [Analysis Pipeline](Analysis-Pipeline) | How repositories are analyzed (static parsing + Claude enrichment) |
| [Multi-Language Support](Multi-Language-Support) | Java, TypeScript, and Go parsers |
| [MCP Tools](MCP-Tools) | MCP tools for Claude Code integration |
| [REST API](REST-API) | HTTP endpoint reference |
| [Incremental Sync](Incremental-Sync) | Scheduled synchronization and change detection |
| [Database Schema](Database-Schema) | Tables, indexes, and migrations |
| [Datadog Integration](Datadog-Integration) | Stack trace correlation with datadog-mcp-server |
| [Configuration Reference](Configuration-Reference) | Environment variables and settings |

---

## What It Does

```
Git Repository ──► Static Parsing ──► Claude Enrichment ──► PostgreSQL
                   (JGit + AST)       (business context)     (classes, methods, endpoints)
                                                                    │
                                                                    ▼
                                                          ┌──────────────────┐
                                                          │  Project Graph   │
                                                          │  (in-memory)     │
                                                          └────────┬─────────┘
                                                                   │
                                                          ┌────────┴─────────┐
                                                          │                  │
                                                          ▼                  ▼
                                                     MCP Tools          REST API
```

1. **Clone & Parse** — Clones repositories via JGit and statically extracts classes, methods, dependencies, and HTTP endpoints using language-specific parsers.
2. **Enrich** — Sends source code to Claude API to generate business descriptions and logic summaries.
3. **Build the Graph** — Generates an in-memory `ProjectGraph` with all nodes (classes), edges (dependencies), entry points (controllers, listeners), and metadata (descriptions, business logic, HTTP endpoints).
4. **Serve Queries** — Exposes the graph via MCP tools and REST API. Any AI agent can query the structure, dependencies, and business context of your project.
5. **Sync** — Incrementally updates the analysis when the repository changes, enriching only modified code.

## Datadog Integration

When used alongside [datadog-mcp-server](https://github.com/waabox/datadog-mcp-server), Datadog error stack traces can be automatically correlated with business context from the graph. See [Datadog Integration](Datadog-Integration).

## Supported Languages

- **Java** — Full AST parsing via JavaParser (Spring Boot annotations)
- **TypeScript / JavaScript** — Regex-based parsing (NestJS, Express)
- **Go** — External analyzer using `go/ast`
