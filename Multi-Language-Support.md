# Multi-Language Support

Domain MCP Server supports three languages, each with a dedicated `SourceParser` implementation. All parsers produce a language-agnostic `ProjectGraph`.

## Java (JavaSourceParser)

**Tool:** JavaParser (AST-based)

### File Discovery
- Pattern: `src/main/java/**/*.java`

### What It Extracts

| Feature | How |
|---------|-----|
| Class names | Fully qualified from package + class declaration |
| Dependencies | Import statements → other project classes |
| Entry points | `@RestController`, `@Controller`, `@KafkaListener` |
| Class types | `@Service`, `@Repository`, `@Entity`, `@Configuration`, etc. |
| Methods | All declared methods with parameters and return types |
| HTTP endpoints | `@GetMapping`, `@PostMapping`, `@RequestMapping`, etc. |
| Exceptions | `throws` declarations |
| Line numbers | From AST node positions |

### Spring Annotations Recognized

```java
@RestController, @Controller     → CONTROLLER (entry point)
@Service                         → SERVICE
@Repository                      → REPOSITORY
@Entity                          → ENTITY
@Configuration                   → CONFIGURATION
@KafkaListener                   → LISTENER (entry point)
@Component                       → resolved by other annotations
```

### HTTP Mapping

```java
@GetMapping("/orders")           → GET /orders
@PostMapping("/orders")          → POST /orders
@PutMapping("/orders/{id}")      → PUT /orders/{id}
@DeleteMapping("/orders/{id}")   → DELETE /orders/{id}
@RequestMapping(method = GET)    → resolved from annotation attributes
```

---

## TypeScript / JavaScript (NodeJsSourceParser)

**Tool:** Regex-based with GraalVM JavaScript evaluation

### File Discovery
- Pattern: `src/**/*.{ts,tsx,js,jsx}`
- Excludes: `node_modules`, `dist`, `.next`, `build`, `coverage`, `__tests__`

### What It Extracts

| Feature | How |
|---------|-----|
| Module names | File path → module identifier |
| Dependencies | ES6 `import` and CommonJS `require()` |
| Entry points | NestJS `@Controller()`, Express app/router files |
| Class types | `@Injectable()` → SERVICE, `@Controller()` → CONTROLLER |
| Functions | Exported functions, class methods |
| HTTP endpoints | NestJS `@Get()`, `@Post()`, Express `app.get()`, `router.post()` |

### NestJS Support

```typescript
@Controller('orders')            → CONTROLLER (entry point)
@Injectable()                    → SERVICE
@Get(':id')                      → GET /orders/:id
@Post()                          → POST /orders
```

### Express Support

```typescript
app.get('/orders', handler)      → GET /orders
router.post('/orders', handler)  → POST /orders
```

### Well-Known Files (Entry Points)
- `main.ts`, `app.ts`, `server.ts`, `index.ts`

---

## Go (GoSourceParser)

**Tool:** External `go-analyzer` binary using Go's `go/ast` and `go/parser`

### File Discovery
- Pattern: all `.go` files

### What It Extracts

| Feature | How |
|---------|-----|
| Package + type names | `package.TypeName` |
| Dependencies | Import paths → other project packages |
| Entry points | HTTP handler registrations |
| Functions | Exported and unexported functions |
| HTTP endpoints | Echo, Gin, Chi framework patterns |
| Structs & interfaces | Type declarations |

### Framework Support

| Framework | Pattern |
|-----------|---------|
| Echo | `e.GET("/path", handler)` |
| Gin | `r.POST("/path", handler)` |
| Chi | `r.Get("/path", handler)` |
| net/http | `http.HandleFunc("/path", handler)` |

### Two-Phase Process

1. Runs the external `go-analyzer` binary which outputs JSON
2. Maps JSON output to `ProjectGraph` entries

> **Note:** The `go-analyzer` binary must be available in the system PATH. It is not bundled with the application.

---

## Language Detection

The system checks for language markers in this order:

1. `src/main/java/` directory → Java
2. `package.json` file → TypeScript/JavaScript
3. `go.mod` file → Go

Only one language parser is used per project.
