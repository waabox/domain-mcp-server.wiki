# Datadog Integration

Domain MCP Server integrates with [datadog-mcp-server](https://github.com/waabox/datadog-mcp-server) to correlate Datadog errors with business context from the domain graph.

## How It Works

The workflow combines two MCP servers:

```
┌───────────────────────────────────────────────────────────────┐
│                    datadog-mcp-server                          │
│            github.com/waabox/datadog-mcp-server               │
│                                                               │
│  1. trace_list_error_traces   →  Get error traces             │
│  2. trace_inspect_error_trace →  Inspect specific trace       │
│  3. log_correlate             →  Get full stack trace          │
│                                                               │
└───────────────────────┬───────────────────────────────────────┘
                        │ stack trace frames
                        ▼
┌───────────────────────────────────────────────────────────────┐
│                    domain-mcp-server                           │
│                       (this project)                           │
│                                                               │
│  4. get_stack_trace_context   →  Business context per frame   │
│  5. get_class_context         →  Deep dive into a class       │
│  6. get_method_context        →  Deep dive into a method      │
│  7. get_class_dependencies    →  System connectivity           │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

## Step-by-Step Workflow

### 1. Get Error Traces from Datadog

Using [datadog-mcp-server](https://github.com/waabox/datadog-mcp-server):

```
Tool: trace_list_error_traces
Args: { service: "order-service", from: "2025-01-15T00:00:00Z", to: "2025-01-15T23:59:59Z" }
```

### 2. Correlate Logs

```
Tool: log_correlate
Args: { traceId: "abc123", service: "order-service", from: "...", to: "..." }
```

Returns the full stack trace with class names, method names, and line numbers.

### 3. Query the Domain Graph

Pass the stack trace to Domain MCP Server:

```
Tool: get_stack_trace_context
Args: {
  stackTrace: [
    { className: "com.example.OrderService", methodName: "createOrder", lineNumber: 45 },
    { className: "com.example.PaymentClient", methodName: "charge", lineNumber: 78 }
  ]
}
```

Returns for each frame:
- **Class context** — What this class does, its type (SERVICE, CONTROLLER, etc.)
- **Method context** — What the method does, business logic steps, known exceptions
- **Graph neighbors** — Dependencies and dependents of that class

Also returns `missingContext` for frames not found in any indexed project.

### 4. Deep Investigation

For classes or methods that need further investigation:

```
Tool: get_class_context
Args: { className: "com.example.PaymentClient" }

Tool: get_class_dependencies
Args: { className: "com.example.PaymentClient" }
```

## What the Graph Adds to Datadog

Without Domain MCP Server, an AI debugging a Datadog trace sees:

```
NullPointerException at OrderService.createOrder(OrderService.java:45)
```

With Domain MCP Server, it sees:

```
NullPointerException at OrderService.createOrder(OrderService.java:45)

Class: OrderService (SERVICE)
Description: Manages order lifecycle including creation, payment, and fulfillment

Method: createOrder
Business Logic:
  1. Validates cart is not empty
  2. Calculates total with discounts
  3. Calls PaymentClient.charge()
  4. Persists order with PENDING status

Known Exceptions:
  - EmptyCartException
  - InvalidDiscountException

Dependencies: OrderRepository, DiscountService, PaymentClient
Dependents: OrderController, CheckoutService
```

This enables reasoning about **why** the error occurred, not just **where**.

## Missing Projects

If `missingContext` includes frames from your codebase:

```
Tool: list_projects       → Check if the project is indexed
Tool: analyze_project     → Index the missing project
```
