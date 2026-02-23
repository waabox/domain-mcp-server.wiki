# Database Schema

PostgreSQL with Flyway migrations. Schema: `domain_mcp`.

## Tables

### projects

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | UUID | PK | Primary key |
| `name` | VARCHAR | NOT NULL | Project name |
| `repository_url` | VARCHAR | NOT NULL, UNIQUE | Git URL |
| `default_branch` | VARCHAR | | Branch analyzed |
| `description` | TEXT | | README-derived description |
| `status` | VARCHAR | NOT NULL, INDEXED | ProjectStatus enum |
| `graph_data` | JSONB | | Serialized ProjectGraph |
| `last_analyzed_at` | TIMESTAMP | | Last successful analysis |
| `last_commit_hash` | VARCHAR | | Last analyzed commit SHA |
| `created_at` | TIMESTAMP | NOT NULL, DEFAULT NOW() | Auto-set via trigger |
| `updated_at` | TIMESTAMP | NOT NULL, DEFAULT NOW() | Auto-updated via trigger |

**Trigger:** `update_updated_at_column()` — Automatically updates `updated_at` on any row modification.

---

### source_classes

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | UUID | PK | Primary key |
| `project_id` | UUID | FK → projects, INDEXED | Parent project |
| `full_class_name` | VARCHAR | NOT NULL, INDEXED | Fully qualified name |
| `simple_name` | VARCHAR | | Short class name |
| `package_name` | VARCHAR | INDEXED | Package path |
| `class_type` | VARCHAR | | ClassType enum value |
| `description` | TEXT | | Claude-generated description |
| `source_file` | VARCHAR | | Relative file path |
| `commit_hash` | VARCHAR | | Commit when analyzed |
| `created_at` | TIMESTAMP | NOT NULL, DEFAULT NOW() | |

**Unique constraint:** `UNIQUE(project_id, full_class_name)`

---

### source_methods

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | UUID | PK | Primary key |
| `class_id` | UUID | FK → source_classes, INDEXED | Parent class |
| `method_name` | VARCHAR | NOT NULL, INDEXED | Method name |
| `description` | TEXT | | Claude-generated description |
| `business_logic` | TEXT | | Newline-separated logic steps |
| `exceptions` | TEXT | | Newline-separated exceptions |
| `http_method` | VARCHAR | | GET, POST, PUT, DELETE, etc. |
| `http_path` | VARCHAR | INDEXED | URL path |
| `line_number` | INTEGER | | Line number in source |
| `created_at` | TIMESTAMP | NOT NULL, DEFAULT NOW() | |

---

### method_parameters

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | UUID | PK | Primary key |
| `method_id` | UUID | FK → source_methods, INDEXED | Parent method |
| `position` | INTEGER | NOT NULL | 0-based parameter position |
| `class_id` | UUID | FK → source_classes, INDEXED | Parameter type class |
| `created_at` | TIMESTAMP | NOT NULL, DEFAULT NOW() | |

**Unique constraint:** `UNIQUE(method_id, position)`

---

## Entity Relationship Diagram

```
┌──────────────┐
│   projects   │
│──────────────│
│ id (PK)      │
│ name         │
│ repository_url│
│ status       │
│ graph_data   │
│ ...          │
└──────┬───────┘
       │ 1:N
       ▼
┌──────────────────┐
│  source_classes   │
│──────────────────│
│ id (PK)          │
│ project_id (FK)  │
│ full_class_name  │
│ class_type       │
│ description      │
│ ...              │
└──────┬───────────┘
       │ 1:N
       ▼
┌──────────────────┐
│  source_methods   │
│──────────────────│
│ id (PK)          │
│ class_id (FK)    │
│ method_name      │
│ business_logic   │
│ http_method      │
│ http_path        │
│ ...              │
└──────┬───────────┘
       │ 1:N
       ▼
┌──────────────────────┐
│  method_parameters    │
│──────────────────────│
│ id (PK)              │
│ method_id (FK)       │
│ position             │
│ class_id (FK) ───────┼──► source_classes
└──────────────────────┘
```

## Migrations

| Migration | Description |
|-----------|-------------|
| V1 | Initial schema: projects, source_classes, source_methods, and legacy tables |
| V2 | Drop unused legacy tables (analysis_results, business_rules, etc.) |
| V3 | Add correlation indexes for stack trace queries |
| V4 | Optimize query indexes |
| V5 | Add `description` column to projects |
| V6 | Add `graph_data` (JSONB) column to projects |
| V7 | Create `method_parameters` table with indexes |
| V8 | Drop dependencies table, add `commit_hash` columns |

## Key Indexes

- `projects.status` — Filter by project status
- `source_classes.project_id` — Find classes by project
- `source_classes.full_class_name` — Lookup by qualified name
- `source_classes.package_name` — Package-level queries
- `source_methods.class_id` — Find methods by class
- `source_methods.method_name` — Lookup by method name
- `source_methods.http_path` — Find by endpoint path
- `method_parameters.method_id` — Find parameters by method
- `method_parameters.class_id` — Find methods using a class as parameter
