# Domain Model

## Aggregate Roots

### Project

The central aggregate root representing a git repository under analysis.

**Fields:**
| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `name` | String | Project name (derived from repo) |
| `repositoryUrl` | RepositoryUrl | Git URL (SSH or HTTPS) |
| `defaultBranch` | String | Branch to analyze |
| `description` | String | README-derived description |
| `status` | ProjectStatus | Current lifecycle state |
| `lastAnalyzedAt` | Instant | Last successful analysis timestamp |
| `lastCommitHash` | String | Last analyzed commit |
| `graphData` | String (JSON) | Serialized ProjectGraph |
| `createdAt` | Instant | Creation timestamp |
| `updatedAt` | Instant | Last update timestamp |

**Lifecycle (State Machine):**

```
PENDING ──────► ANALYZING ──────► ANALYZED
                    │                │
                    │                ├──► SYNCING ──► ANALYZED
                    │                │       │
                    ▼                │       ▼
                  ERROR ◄────────────┘    ERROR
                    │                       │
                    ├──► ANALYZING           ├──► SYNCING
                    └──► SYNCING            └──► ANALYZING
```

**Domain Methods:**
- `startAnalysis()` — Transitions to ANALYZING
- `analysisCompleted(commitHash)` — Transitions to ANALYZED
- `startSync()` — Transitions to SYNCING
- `syncCompleted(commitHash)` — Transitions to ANALYZED
- `markError()` — Transitions to ERROR
- `updateGraphData(json)` — Stores serialized graph
- `updateDescription(desc)` — Sets README description

### SourceClass

Represents an extracted class/module from a repository.

**Fields:**
| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `projectId` | UUID | FK to Project |
| `fullClassName` | String | Fully qualified name |
| `simpleName` | String | Short class name |
| `packageName` | String | Package/module path |
| `classType` | ClassType | Category (CONTROLLER, SERVICE, etc.) |
| `description` | String | Claude-generated description |
| `sourceFile` | String | Relative file path |
| `commitHash` | String | Commit when analyzed |

### SourceMethod

Represents an extracted method/function.

**Fields:**
| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `classId` | UUID | FK to SourceClass |
| `methodName` | String | Method name |
| `description` | String | Claude-generated description |
| `businessLogic` | List\<String\> | Step-by-step logic description |
| `exceptions` | List\<String\> | Exception scenarios |
| `httpMethod` | String | GET, POST, etc. (nullable) |
| `httpPath` | String | URL path (nullable) |
| `lineNumber` | Integer | Line number in source |

### MethodParameter

Links a method parameter to a known project class.

**Fields:**
| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `methodId` | UUID | FK to SourceMethod |
| `position` | int | 0-based parameter position |
| `classId` | UUID | FK to SourceClass (the parameter's type) |

## Value Objects

### RepositoryUrl

Immutable value object representing a git repository URL.

- Validates HTTPS (`https://github.com/org/repo.git`) and SSH (`git@github.com:org/repo.git`) patterns
- Methods: `value()`, `isSsh()`, `isHttps()`, `repositoryName()`

### ClassType (Enum)

| Value | Description |
|-------|-------------|
| `CONTROLLER` | HTTP request handler |
| `SERVICE` | Business logic |
| `REPOSITORY` | Data access |
| `ENTITY` | Domain entity |
| `DTO` | Data transfer object |
| `CONFIGURATION` | App configuration |
| `LISTENER` | Event/message listener |
| `UTILITY` | Helper class |
| `EXCEPTION` | Custom exception |
| `OTHER` | Uncategorized |

Helper methods:
- `isRequestHandler()` — true for CONTROLLER
- `containsBusinessLogic()` — true for CONTROLLER, SERVICE, LISTENER

### ProjectStatus (Enum)

| Value | Description |
|-------|-------------|
| `PENDING` | Created, not yet analyzed |
| `ANALYZING` | Analysis in progress |
| `ANALYZED` | Successfully analyzed |
| `ERROR` | Analysis or sync failed |
| `SYNCING` | Incremental sync in progress |

- `isProcessing()` — returns true for ANALYZING or SYNCING

## Shared

### DomainException

Business error with an error code. Used for:
- `PROJECT_NOT_FOUND`
- `PROJECT_ALREADY_EXISTS`
- `PROJECT_INVALID_TRANSITION`

### Preconditions

Validation utility with:
- `requireNonNull(obj, msg)`
- `requireNonBlank(str, msg)`
- `require(condition, msg)`
- `requireNonNegative(value, msg)`
