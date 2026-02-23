# Datadog Correlation

The primary use case of Domain MCP Server is correlating Datadog error traces with business context from source code. This enables AI-assisted root cause analysis.

## Workflow

```
┌───────────────────────────────────────────────────────────────┐
│                     Datadog MCP Server                        │
│                                                               │
│  1. trace_list_error_traces  →  Get error traces              │
│  2. trace_inspect_error_trace →  Inspect specific trace       │
│  3. log_correlate            →  Get full stack trace          │
│                                                               │
└───────────────────────┬───────────────────────────────────────┘
                        │ stack trace frames
                        ▼
┌───────────────────────────────────────────────────────────────┐
│                    Domain MCP Server                          │
│                                                               │
│  4. get_stack_trace_context  →  Business context per frame    │
│  5. get_class_context        →  Deep dive into class          │
│  6. get_method_context       →  Deep dive into method         │
│  7. get_class_dependencies   →  System connectivity           │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

## Step-by-Step

### 1. Get Error Traces from Datadog

```
Tool: trace_list_error_traces
Args: { service: "order-service", from: "2025-01-15T00:00:00Z", to: "2025-01-15T23:59:59Z" }
```

Returns a list of error traces with trace IDs, timestamps, and error messages.

### 2. Correlate Logs

```
Tool: log_correlate
Args: { traceId: "abc123", service: "order-service", from: "...", to: "..." }
```

Returns the full stack trace with class names, method names, and line numbers.

### 3. Get Stack Trace Context

**This is the key step.** Pass the extracted stack trace to Domain MCP Server:

```
Tool: get_stack_trace_context
Args: {
  stackTrace: [
    { className: "com.example.OrderService", methodName: "createOrder", lineNumber: 45 },
    { className: "com.example.PaymentClient", methodName: "charge", lineNumber: 78 },
    { className: "com.example.OrderController", methodName: "create", lineNumber: 23 }
  ]
}
```

Returns for each frame:
- **Class context** — What this class does, its type (SERVICE, CONTROLLER, etc.)
- **Method context** — What the method does, business logic steps, known exceptions
- **Graph neighbors** — Dependencies and dependents of this class

Also returns `missingContext` for frames not found in any indexed project (e.g., framework classes).

### 4. Deep Investigation

For specific classes or methods that need further investigation:

```
Tool: get_class_context
Args: { className: "com.example.PaymentClient" }

Tool: get_method_context
Args: { className: "com.example.PaymentClient", methodName: "charge" }

Tool: get_class_dependencies
Args: { className: "com.example.PaymentClient" }
```

### 5. Check Missing Projects

If `missingContext` includes frames from your codebase:

```
Tool: list_projects
→ Check if the project is indexed

Tool: POST /api/projects/analyze
→ Index the missing project
```

## What Context Provides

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
Description: Creates a new order from cart items
Business Logic:
  1. Validates cart is not empty
  2. Calculates total with discounts
  3. Calls PaymentClient.charge()
  4. Persists order with PENDING status
  5. Publishes OrderCreatedEvent

Known Exceptions:
  - EmptyCartException (when cart has no items)
  - InvalidDiscountException (when discount code is expired)

Dependencies: OrderRepository, DiscountService, PaymentClient, EventPublisher
Dependents: OrderController, CheckoutService
```

This enables the AI to reason about **why** the error occurred, not just **where**.

## Best Practices

1. **Always start with `get_stack_trace_context`** — It gives you the full picture in one call
2. **Use `get_class_dependencies` for connectivity** — Understand how the error propagates through the system
3. **Check `missingContext`** — If important frames are missing, index the project
4. **Use `graph_query` for exploration** — Quick way to understand a service's API surface
