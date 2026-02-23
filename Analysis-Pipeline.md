# Analysis Pipeline

Repository analysis is a two-phase process: **static parsing** (fast, reliable) followed by **Claude enrichment** (optional, adds business context).

## Overview

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐     ┌──────────────┐
│  Git Clone  │ ──► │Static Parse  │ ──► │  Persist DB │ ──► │   Claude     │
│  (JGit)     │     │(SourceParser)│     │ (classes,   │     │ Enrichment   │
│             │     │              │     │  methods)   │     │ (optional)   │
└─────────────┘     └──────────────┘     └─────────────┘     └──────────────┘
```

## Phase 1: Static Parsing

### 1. Clone Repository

Uses JGit to clone the repository to a temporary directory (`/tmp/domain-mcp-repos/`).

- Supports HTTPS and SSH URLs
- SSH authentication via configured key path (`GIT_SSH_KEY_PATH`)
- Configurable timeout (`git.timeout-seconds`, default: 300s)

### 2. Select Language Parser

The system auto-detects the language and selects the appropriate `SourceParser`:

| Language | Parser | Detection |
|----------|--------|-----------|
| Java | `JavaSourceParser` | Presence of `src/main/java/` |
| TypeScript/JS | `NodeJsSourceParser` | Presence of `package.json` |
| Go | `GoSourceParser` | Presence of `go.mod` |

### 3. Build ProjectGraph

The parser executes these steps:

1. **Discover files** — Find all source files matching language patterns
2. **Extract identifiers** — Parse class/module names, package paths
3. **Extract dependencies** — Parse imports and references
4. **Identify entry points** — Controllers, listeners, main files
5. **Extract methods** — Names, parameters, return types, line numbers
6. **Extract HTTP endpoints** — Annotations/decorators → method + path

All data populates a language-agnostic `ProjectGraph`.

### 4. Read README

Reads `README.md` from the repository root, truncates to 10KB, and stores as the project description.

### 5. Persist to Database

- Creates `SourceClass` records for each class/module
- Creates `SourceMethod` records for each method/function
- Creates `MethodParameter` records linking method params to known classes
- Stores serialized `ProjectGraph` as JSON in `projects.graph_data`

## Phase 2: Claude Enrichment

Runs only if `ANTHROPIC_API_KEY` is configured. If absent, the system works with structural data only.

### Batch Processing

- Classes are batched in groups of 20 (`BATCH_SIZE=20`)
- Maximum 5 concurrent Claude API calls (`MAX_CONCURRENT_CLAUDE_REQUESTS=5`)
- Uses Claude Sonnet 4 (`claude-sonnet-4-20250514`)
- 4096 max tokens per request

### What Claude Generates

For each class, Claude receives:
- The full source code
- Pre-extracted structural data (methods, annotations, imports)
- Language context

Claude returns:
- **Class description** — What this class does and why it exists
- **Corrected ClassType** — May override static detection
- **Per-method enrichment:**
  - Description (what the method does)
  - Business logic steps (ordered list)
  - Exception scenarios

### Enrichment Application

Results are applied via SQL UPDATE queries:
- `SourceClass.description` and `classType` updated
- `SourceMethod.description`, `businessLogic`, and `exceptions` updated

## Analysis Order

The `ProjectGraph.analysisOrder()` method determines the order for Claude enrichment:

1. **Entry points first** — Controllers, listeners (they define the API)
2. **Dependencies next** — BFS traversal from entry points
3. **Orphans last** — Classes with no incoming/outgoing edges

This ensures that when Claude analyzes a class, the classes it depends on may already have context.

## Performance Characteristics

| Phase | Complexity | Typical Duration |
|-------|-----------|------------------|
| Git clone | O(repo size) | 5-30s |
| Static parse | O(files) | 1-10s |
| DB persist | O(classes + methods) | 1-5s |
| Claude enrichment | O(classes) / batch | 30s-5min |

## Error Handling

- If Claude enrichment fails for a class, the class retains its static data
- If the entire analysis fails, the project transitions to `ERROR` state
- The `fixMissed` parameter re-analyzes classes that lack enrichment
