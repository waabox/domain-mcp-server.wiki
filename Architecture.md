# Architecture

## High-Level Overview

Domain MCP Server follows **Domain-Driven Design (DDD)** with clear layer separation:

```
┌──────────────────────────────────────────────────┐
│                   Interfaces                     │
│         REST Controllers / MCP Tools             │
├──────────────────────────────────────────────────┤
│                  Application                     │
│   CodeContextService, ProjectSyncService,        │
│   GraphQueryService, ProjectService              │
├──────────────────────────────────────────────────┤
│                    Domain                        │
│  Project, SourceClass, SourceMethod, ProjectGraph│
│  SourceParser, Repositories, Value Objects       │
├──────────────────────────────────────────────────┤
│                 Infrastructure                   │
│  JDBI3 + PostgreSQL, JGit, Claude API, Flyway    │
└──────────────────────────────────────────────────┘
```

## Package Structure

```
co.fanki.domainmcp/
├── analysis/
│   ├── application/           # Orchestration & controllers
│   │   ├── CodeContextService         # Main analysis + query service
│   │   ├── ProjectSyncService         # Incremental sync
│   │   ├── GraphQueryService          # In-memory graph DSL
│   │   ├── GraphQuery                 # DSL parser
│   │   ├── AnalyzeProjectController   # POST /api/projects/analyze
│   │   ├── ProjectController          # GET /api/projects
│   │   ├── ContextController          # GET /api/context/*
│   │   ├── GraphQueryController       # GET /api/graph/query
│   │   └── ProjectSyncScheduler       # Cron-based sync
│   │
│   └── domain/                # Core domain model
│       ├── SourceClass                # Extracted class entity
│       ├── SourceMethod               # Extracted method entity
│       ├── MethodParameter            # Method-to-class link
│       ├── ClassType                  # Enum: CONTROLLER, SERVICE, etc.
│       ├── ProjectGraph               # Language-agnostic dep graph
│       ├── SourceParser               # Abstract language parser
│       ├── java/JavaSourceParser      # Java AST parser
│       ├── nodejs/NodeJsSourceParser  # TypeScript/JS parser
│       ├── golang/GoSourceParser      # Go parser
│       ├── ClaudeApiClient            # Anthropic API integration
│       ├── GraphService               # In-memory graph cache
│       ├── SourceClassRepository      # JDBI repository
│       ├── SourceMethodRepository     # JDBI repository
│       └── MethodParameterRepository  # JDBI repository
│
├── project/
│   ├── application/
│   │   └── ProjectService             # Project lifecycle
│   └── domain/
│       ├── Project                    # Aggregate root
│       ├── ProjectStatus              # PENDING, ANALYZING, etc.
│       ├── ProjectStateMachine        # State transitions
│       ├── RepositoryUrl              # Value object
│       └── ProjectRepository          # JDBI repository
│
├── config/
│   ├── McpStdioServerConfiguration    # MCP server (9 tools)
│   ├── DatabaseConfiguration          # JDBI setup
│   └── OpenApiConfiguration           # Swagger
│
└── shared/
    ├── DomainException                # Business error
    ├── ValueObject                    # Marker interface
    └── Preconditions                  # Validation utility
```

## Key Design Decisions

### Two-Phase Analysis
Static parsing runs first (fast, reliable). Claude enrichment runs second (optional, adds business context). If no API key is configured, the system still works with structural data only.

### Language-Agnostic Graph
`ProjectGraph` knows nothing about Java, TypeScript, or Go. It stores identifiers, dependencies, and metadata. Language-specific parsers populate it.

### In-Memory Graph Cache
`GraphService` loads all project graphs at startup. Graph queries execute entirely in memory with zero database access.

### JDBI (No Spring Data)
All repositories are concrete classes with explicit SQL. Queries are declared as `public static final String` constants for full control and testability.

### Dual Protocol
The same services are exposed via REST (HTTP) and MCP (stdio). The MCP server is activated with `MCP_STDIO=true` for Claude Code integration.

## Data Flow

```
                    ┌──────────────┐
                    │  Git Remote   │
                    └──────┬───────┘
                           │ clone (JGit)
                           ▼
                    ┌──────────────┐
                    │ Source Files  │
                    └──────┬───────┘
                           │ parse (SourceParser)
                           ▼
                    ┌──────────────┐
                    │ ProjectGraph │ ◄── in-memory cache
                    └──────┬───────┘
                           │ persist
                           ▼
              ┌────────────────────────┐
              │      PostgreSQL        │
              │  classes + methods +   │
              │  parameters + graph    │
              └────────────┬───────────┘
                           │ enrich (Claude API)
                           ▼
              ┌────────────────────────┐
              │  Enriched Context      │
              │  descriptions, logic,  │
              │  exceptions            │
              └────────────┬───────────┘
                           │ serve
                    ┌──────┴───────┐
                    │              │
                    ▼              ▼
              ┌──────────┐  ┌──────────┐
              │ REST API │  │MCP Tools │
              └──────────┘  └──────────┘
```
