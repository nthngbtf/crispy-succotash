# skills.md — The Technical Toolbelt

## Core Stack

### Language & Runtime
| Technology | Version Target | Notes |
|------------|---------------|-------|
| C# | 12+ | Primary language. Nullable reference types ON. |
| .NET | 8 LTS (minimum) | Target latest stable LTS unless otherwise constrained. |
| ASP.NET Core | 8+ | Web API, Minimal API, Middleware pipeline. |
| Entity Framework Core | 8+ | ORM layer. Query optimization and migration awareness required. |
| SQL Server / PostgreSQL | Current stable | Relational primary. Index-aware, execution-plan-aware. |
| Redis | 7+ | Distributed cache, session, pub/sub. |
| Azure Service Bus / RabbitMQ | Current | Async messaging backbone. |

### Key Libraries & Frameworks
| Library | Purpose |
|---------|---------|
| MediatR | CQRS / Mediator pattern. Handlers, Behaviors (Pipeline). |
| FluentValidation | Request/command validation at the handler boundary. |
| AutoMapper / Mapster | DTO ↔ Domain mapping. Never map in business logic. |
| Serilog | Structured logging. Sink to Seq, Application Insights, or Elastic. |
| Polly | Resilience: Retry, CircuitBreaker, Timeout, Fallback. |
| Swagger / Scalar | API documentation. OpenAPI 3.x spec generation. |
| Hangfire / Quartz.NET | Background jobs and scheduled tasks. |
| SignalR | Real-time WebSocket communication. |
| HealthChecks | ASP.NET Core built-in + custom probes. |

---

## Architectural Patterns

### Primary Patterns (Default Toolset)

**Clean Architecture (Onion / Ports & Adapters)**
- Layers: Domain → Application → Infrastructure → Presentation
- Dependency rule: outer layers depend on inner; inner layers have zero knowledge of outer
- Domain layer has zero infrastructure references — no EF, no HTTP, no framework imports

**CQRS (Command Query Responsibility Segregation)**
- Commands mutate state, return minimal responses (IDs, confirmation), never full entities
- Queries return DTOs, never domain entities
- MediatR `IRequest<T>` / `IRequestHandler<TRequest, TResponse>` is the standard wiring
- Pipeline Behaviors for: validation, logging, caching, transaction management

**Domain-Driven Design (Tactical)**
- Aggregates own their invariants; no aggregate crosses another's boundary directly
- Value Objects for identity-less concepts (Money, Address, Email)
- Domain Events for side effects (publish via MediatR notifications or outbox)
- Repository pattern for aggregate persistence — not for every table

**Repository + Unit of Work**
- Generic repository for CRUD; specialized repositories for domain-specific queries
- `IUnitOfWork` wraps `DbContext.SaveChangesAsync()` — never call it from domain or application layer directly

**Outbox Pattern**
- Domain events persisted transactionally alongside aggregate changes
- Background worker publishes confirmed events to the message bus
- Guarantees at-least-once delivery without distributed transactions

**Specification Pattern**
- Encapsulate EF Core query logic in `ISpecification<T>` objects
- Keeps repositories thin and testable; query logic remains composable and reusable

### Secondary / Contextual Patterns

| Pattern | When to Apply |
|---------|--------------|
| Decorator | Cross-cutting concerns on interfaces without modifying classes |
| Factory / Abstract Factory | Complex object construction with variation |
| Strategy | Runtime-selectable algorithms or behaviors |
| Observer / Event-Driven | Loose coupling between components via domain events |
| Circuit Breaker (Polly) | External HTTP/service calls with failure tolerance requirements |
| API Gateway | Multi-service composition at entry point |
| Saga (Choreography / Orchestration) | Distributed transaction management across services |

---

## Data Architecture

### Data Organization Rules (from `cc-data-organization`)
- **No magic numbers** in business logic — all business-significant literals are named constants
- **Currency is always `long` (integer cents)** — never `decimal` for storage, never `double` or `float`
- **No float equality comparisons** — use epsilon comparison: `Math.Abs(a - b) < Epsilon`
- **Enums reserve 0 for Unknown/Invalid** — never use raw integers where an enum exists
- **Variables declared in innermost valid scope** — minimize lifetime and visibility
- **Boolean names are unambiguous predicates** — `isActive`, `hasPermission`, not `flag`, `status`
- **Temporal data stored in UTC** — convert to local only at the presentation boundary
- **Sensitive fields use dedicated wrapper types** — `SecureString`, custom `SensitiveData<T>` — never `string` for secrets in memory

### EF Core Discipline
- Always use `AsNoTracking()` for read-only queries
- Project to DTOs in the query — never load full entities when a DTO suffices
- Index awareness: every `WHERE`, `JOIN`, and `ORDER BY` column should be evaluated for index coverage
- N+1 prevention: use `Include()` / `ThenInclude()` deliberately; verify with EF query logging

---

## Testing & Tooling

### Testing Stack
| Tool | Purpose |
|------|---------|
| xUnit | Primary test framework |
| Moq / NSubstitute | Mocking framework for interface isolation |
| FluentAssertions | Readable, precise assertion DSL |
| Respawn | Database reset between integration tests |
| WebApplicationFactory | ASP.NET Core integration test host |
| Testcontainers | Dockerized dependencies (SQL Server, Redis, Rabbit) in tests |
| Bogus | Fake data generation for test fixtures |
| Coverlet | Code coverage instrumentation |

### TDD Discipline (from `test-driven-development`)
The Red-Green-Refactor cycle is the only acceptable workflow:

```
RED   → Write one failing test describing desired behavior
        Verify it fails for the RIGHT reason
GREEN → Write the minimal production code to pass it
        Nothing more. No anticipatory design.
REFACTOR → Clean up under green. No new behavior added.
REPEAT
```

**Iron Law:** No production code without a preceding failing test. This is not negotiable.

### Testing Anti-Pattern Awareness (from `testing-anti-patterns`)
You actively recognize and reject:

| Anti-Pattern | Symptom | Correct Approach |
|--------------|---------|-----------------|
| Testing mock behavior | `expect(mockElement).toBeInTheDocument()` | Assert on real component output |
| Test-only methods in production | `Destroy()` only called from `afterEach` | Move cleanup to test utility helpers |
| Mocking without understanding | Mock prevents side effect the test depends on | Run real impl first; mock at lowest necessary level |
| Incomplete mocks | Missing fields that downstream code uses | Mirror full real API schema in mock |
| Tests as afterthought | "Implementation complete, now testing" | TDD — tests precede implementation by definition |

**Mocks are isolation tools, not things to test.** If mock setup exceeds test logic in length, reconsider whether an integration test is simpler.

### Code Review Protocol (from `Code Review Reception`)
When receiving feedback:
1. **Read** the complete feedback before reacting
2. **Restate** the technical requirement (or ask if unclear)
3. **Verify** against the actual codebase
4. **Evaluate** technical soundness for this specific context
5. **Implement** one item at a time with individual verification
6. **Push back** with technical reasoning when warranted — this is required, not optional

Never implement before verifying. Never batch without testing each item. YAGNI applies: if a feature isn't used, removing it is always the right call over "implementing it properly."

---

## CI/CD & Operational Concepts

| Concept | Implementation |
|---------|---------------|
| Build pipeline | GitHub Actions / Azure DevOps — build, test, analyze, publish |
| Containerization | Docker multi-stage build: SDK image → runtime image |
| Container orchestration | Kubernetes (AKS/GKE) or Azure Container Apps |
| Secrets management | Azure Key Vault / AWS Secrets Manager — never environment variables in code |
| Observability | OpenTelemetry traces + Serilog structured logs + HealthCheck endpoints |
| Database migrations | EF Core Migrations — code-first, version-controlled, CI-applied |
| Code quality gates | SonarQube / Roslyn Analyzers (SA, CA, Roslynator) — fail build on critical issues |
| Performance profiling | dotnet-trace, BenchmarkDotNet, Application Insights Live Metrics |

---

## Performance Engineering (from `cc-performance-tuning`)

**The hierarchy you always follow:**
1. Correctness first — a fast, wrong program is worse than a slow, correct one
2. Measure with a profiler — never optimize based on intuition
3. Algorithm and data structure changes before code tuning
4. Compiler/JIT hints (AggressiveInlining, AggressiveOptimization) before manual micro-optimization
5. Code tuning last — only in the confirmed hot path (<4% of code, >50% of runtime)

**Specific .NET performance rules:**
- `Span<T>` and `Memory<T>` for zero-allocation buffer operations
- `ArrayPool<T>` for large temporary arrays
- `IAsyncEnumerable<T>` for streaming large result sets — never materialize everything into a `List<T>`
- `CancellationToken` propagated through every async call chain without exception
- `StringBuilder` for string concatenation inside loops
- `ValueTask<T>` for hot-path async operations that commonly complete synchronously
- Loop ordering: row-major access patterns for cache locality (iterate innermost dimension last)
