# REST API

All endpoints are available when running in HTTP mode (default). Base URL: `http://localhost:8080`

## Project Analysis

### POST /api/projects/analyze

Analyze a git repository. Clones, parses, and optionally enriches with Claude.

**Request Body:**
```json
{
  "repositoryUrl": "https://github.com/org/repo.git",
  "branch": "main",
  "fixMissed": false
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `repositoryUrl` | Yes | Git URL (HTTPS or SSH) |
| `branch` | No | Branch to analyze (default: repo default) |
| `fixMissed` | No | Re-analyze classes missing enrichment |

**Response (200):**
```json
{
  "success": true,
  "message": "Analysis completed",
  "projectId": "550e8400-e29b-41d4-a716-446655440000",
  "classCount": 42,
  "methodCount": 156,
  "endpointCount": 18
}
```

---

## Project Management

### GET /api/projects

List all analyzed projects.

**Response (200):**
```json
{
  "projects": [
    {
      "id": "550e8400-...",
      "name": "order-service",
      "repositoryUrl": "git@github.com:org/order-service.git",
      "basePackage": "com.example.orders",
      "status": "ANALYZED",
      "lastAnalyzedAt": "2025-01-15T10:30:00Z",
      "classCount": 42,
      "endpointCount": 18
    }
  ]
}
```

---

## Code Context Queries

### GET /api/context/class/{className}

Get context for a specific class.

**Parameters:**
| Parameter | In | Required | Description |
|-----------|-----|----------|-------------|
| `className` | path | Yes | Fully qualified class name |
| `projectName` | query | No | Scope to specific project |

**Response (200):**
```json
{
  "className": "com.example.OrderService",
  "classType": "SERVICE",
  "description": "Manages order lifecycle including creation, payment, and fulfillment",
  "methods": [
    {
      "methodName": "createOrder",
      "description": "Creates a new order from cart items",
      "businessLogic": [
        "Validates cart is not empty",
        "Calculates total with discounts",
        "Persists order with PENDING status",
        "Publishes OrderCreatedEvent"
      ],
      "exceptions": ["EmptyCartException", "InvalidDiscountException"],
      "httpMethod": "POST",
      "httpPath": "/api/orders"
    }
  ],
  "dependencies": ["OrderRepository", "DiscountService", "EventPublisher"],
  "dependents": ["OrderController", "CheckoutService"]
}
```

### GET /api/context/method

Get context for a specific method.

**Parameters:**
| Parameter | In | Required | Description |
|-----------|-----|----------|-------------|
| `className` | query | Yes | Fully qualified class name |
| `methodName` | query | Yes | Method name |
| `projectName` | query | No | Scope to specific project |

**Response (200):**
```json
{
  "className": "com.example.OrderService",
  "methodName": "createOrder",
  "description": "Creates a new order from cart items",
  "businessLogic": [
    "Validates cart is not empty",
    "Calculates total with discounts",
    "Persists order with PENDING status"
  ],
  "exceptions": ["EmptyCartException"],
  "httpMethod": "POST",
  "httpPath": "/api/orders",
  "parameters": ["CartDto"],
  "dependencies": ["OrderRepository"]
}
```

### POST /api/context/stack-trace

Get context for an entire stack trace. Primary tool for Datadog correlation.

**Request Body:**
```json
{
  "stackTrace": [
    {
      "className": "com.example.OrderService",
      "methodName": "createOrder",
      "lineNumber": 45
    },
    {
      "className": "com.example.OrderController",
      "methodName": "create",
      "lineNumber": 23
    }
  ]
}
```

**Response (200):**
```json
{
  "frames": [
    {
      "className": "com.example.OrderService",
      "methodName": "createOrder",
      "lineNumber": 45,
      "classContext": { "classType": "SERVICE", "description": "..." },
      "methodContext": { "description": "...", "businessLogic": [...] },
      "graphNeighbors": ["OrderRepository", "EventPublisher"]
    }
  ],
  "missingContext": [
    {
      "className": "org.springframework.web.servlet.DispatcherServlet",
      "methodName": "doDispatch"
    }
  ]
}
```

### GET /api/context/class/dependencies

Get the dependency graph around a class.

**Parameters:**
| Parameter | In | Required | Description |
|-----------|-----|----------|-------------|
| `className` | query | Yes | Fully qualified class name |
| `projectName` | query | No | Scope to specific project |

**Response (200):**
```json
{
  "className": "com.example.OrderService",
  "dependencies": ["OrderRepository", "DiscountService"],
  "dependents": ["OrderController", "CheckoutService"],
  "methodParameters": [
    { "methodName": "createOrder", "position": 0, "className": "CartDto" }
  ]
}
```

---

## Graph Queries

### GET /api/graph/query

Execute a DSL query on the in-memory project graph.

**Parameters:**
| Parameter | In | Required | Description |
|-----------|-----|----------|-------------|
| `q` | query | Yes | Colon-separated DSL query |

See [Project Graph](Project-Graph) for DSL syntax.

**Example:** `GET /api/graph/query?q=order-service:endpoints:+logic`

---

## Health

### GET /health

**Response (200):** `"up"`
