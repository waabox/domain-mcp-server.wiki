# Project Graph

The `ProjectGraph` is a language-agnostic, in-memory dependency graph that powers fast queries and Datadog correlation.

## Structure

```
ProjectGraph
├── nodes: Map<identifier, sourceFile>
├── edges: Map<identifier, Set<identifier>>      # dependencies
├── entryPoints: Set<identifier>                  # controllers, listeners
├── classIdMapping: Map<identifier, classId>      # DB binding
├── methodParameters: Map<classId, Map<method, List<MethodParameterLink>>>
├── nodeInfoMap: Map<identifier, NodeInfo>         # classType + description
└── methodInfoMap: Map<identifier, List<MethodInfo>> # methods with logic
```

### NodeInfo
```
{ classType: String, description: String }
```

### MethodInfo
```
{
  methodName: String,
  description: String,
  businessLogic: List<String>,
  exceptions: List<String>,
  httpMethod: String,       // nullable
  httpPath: String,         // nullable
  lineNumber: Integer
}
```

## Graph Operations

| Method | Description |
|--------|-------------|
| `addNode(id, file)` | Add a class/module |
| `addDependency(from, to)` | Add edge (both must exist) |
| `markAsEntryPoint(id)` | Mark as controller/listener |
| `dependencies(id)` | Outgoing edges |
| `dependents(id)` | Incoming edges (reverse lookup) |
| `resolve(id)` | All neighbors (deps + dependents) |
| `analysisOrder()` | BFS from entry points |
| `allEndpoints()` | All HTTP endpoints across graph |
| `toJson()` / `fromJson()` | Serialize to/from JSON |

## In-Memory Cache

`GraphService` maintains a cache of all project graphs:

- Loaded at application startup from `projects.graph_data` (JSONB)
- Queried by `projectId` or `projectName`
- Updated when analysis or sync completes
- Zero database access for graph queries

## Graph Query DSL

Execute queries on the in-memory graph using a colon-separated DSL.

### Syntax

```
project:target[:navigation]*[:+include]*[:?check]
```

### Token Types

| Prefix | Type | Description |
|--------|------|-------------|
| (none) | NAVIGATE | Traverse to a vertex or keyword |
| `+` | INCLUDE | Projection modifier |
| `?` | CHECK | Existence predicate |

### Keywords

| Keyword | Description |
|---------|-------------|
| `endpoints` | All HTTP endpoints in the project |
| `classes` | All classes in the project |
| `entrypoints` | All entry point classes |

### Navigation

After navigating to a class vertex, you can further navigate:

| Segment | Description |
|---------|-------------|
| `methods` | List all methods of the class |
| `dependencies` | Outgoing edges |
| `dependents` | Incoming edges |

### Include Modifiers

| Modifier | Description |
|----------|-------------|
| `+logic` | Include business logic and descriptions |
| `+dependencies` | Include dependency information |

### Examples

```
# All endpoints in order-service
order-service:endpoints

# All endpoints with business logic
order-service:endpoints:+logic

# Navigate to a specific class
order-service:UserService

# Methods of a class with logic
order-service:UserService:methods:+logic

# Check if a method exists
order-service:UserService:?createUser

# All entry points
order-service:entrypoints

# Dependencies of a class
order-service:UserService:dependencies
```

### REST Endpoint

```
GET /api/graph/query?q=order-service:endpoints:+logic
```

### MCP Tool

```json
{
  "tool": "graph_query",
  "arguments": {
    "query": "order-service:endpoints:+logic"
  }
}
```
