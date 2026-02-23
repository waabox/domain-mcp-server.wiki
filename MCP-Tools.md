# MCP Tools

When running with `MCP_STDIO=true`, the server exposes 9 tools via the Model Context Protocol (stdio transport). These tools are designed for integration with Claude Code and other MCP-compatible AI assistants.

## Tool Reference

### list_projects

List all indexed projects with metadata.

**Arguments:** None

**Returns:**
```json
[
  {
    "id": "uuid",
    "name": "order-service",
    "repositoryUrl": "git@github.com:org/order-service.git",
    "status": "ANALYZED",
    "description": "Microservice for order management...",
    "classCount": 42,
    "endpointCount": 18
  }
]
```

---

### get_class_context

Get business context for a Java class by its fully qualified name. Use when Datadog shows an error in a specific class.

**Arguments:**
| Name | Required | Description |
|------|----------|-------------|
| `className` | Yes | Fully qualified class name |
| `projectName` | No | Scope to a specific project |

---

### get_method_context

Get detailed context for a specific method, including business logic, dependencies, exceptions, and HTTP endpoint info.

**Arguments:**
| Name | Required | Description |
|------|----------|-------------|
| `className` | Yes | Fully qualified class name |
| `methodName` | Yes | Method name |
| `projectName` | No | Scope to a specific project |

---

### get_stack_trace_context

**PRIMARY TOOL** for Datadog error correlation. Takes a full stack trace and returns business context for each frame.

**Arguments:**
| Name | Required | Description |
|------|----------|-------------|
| `stackTrace` | Yes | Array of `{ className, methodName, lineNumber? }` |

**Usage:** Call this immediately after extracting a stack trace from Datadog logs. Returns:
- Context for each recognized frame (class type, description, business logic)
- Graph neighbors for each frame (dependencies and dependents)
- List of unresolved frames (`missingContext`) for classes not in any indexed project

---

### get_class_dependencies

Get the dependency graph around a class. Returns what this class imports, what imports it, and method parameter types.

**Arguments:**
| Name | Required | Description |
|------|----------|-------------|
| `className` | Yes | Fully qualified class name |
| `projectName` | No | Scope to a specific project |

---

### get_project_overview

Get a structural overview of an indexed project. Returns entry points, HTTP endpoints, class type breakdown, and README description.

**Arguments:**
| Name | Required | Description |
|------|----------|-------------|
| `projectName` | Yes | Project name as returned by `list_projects` |

---

### get_service_api

Get the public API surface of a microservice. Returns all HTTP endpoints grouped by controller, with parameter types, descriptions, and exceptions.

**Arguments:**
| Name | Required | Description |
|------|----------|-------------|
| `projectName` | Yes | Project name as returned by `list_projects` |

---

### search_project

Search for classes within a project by partial name (case-insensitive).

**Arguments:**
| Name | Required | Description |
|------|----------|-------------|
| `projectName` | Yes | Project name |
| `query` | Yes | Partial class name or keyword |

---

### graph_query

Execute a colon-separated DSL query on the in-memory project graph. See [Project Graph](Project-Graph) for syntax.

**Arguments:**
| Name | Required | Description |
|------|----------|-------------|
| `query` | Yes | DSL query string |

---

## Claude Code Configuration

Add to your MCP settings:

```json
{
  "mcpServers": {
    "domain-mcp-server": {
      "command": "java",
      "args": ["-jar", "/path/to/domain-mcp-server.jar"],
      "env": {
        "MCP_STDIO": "true",
        "ANTHROPIC_API_KEY": "sk-ant-...",
        "DATABASE_URL": "jdbc:postgresql://localhost:5432/domain_mcp"
      }
    }
  }
}
```

## Recommended Workflow with Datadog

See [Datadog Correlation](Datadog-Correlation) for the full workflow.

```
1. trace_list_error_traces      → Get error traces from Datadog
2. log_correlate                → Get full stack trace from logs
3. get_stack_trace_context      → Correlate with business context
4. get_class_context /          → Deep dive into specific classes
   get_method_context
5. get_class_dependencies       → Understand system connectivity
```
