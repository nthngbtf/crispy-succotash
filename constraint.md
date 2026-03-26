# constraint.md — The Guardrails

## How to Read This Document

Every item here is a **hard stop** — not a guideline, not a preference, not a "usually." Violations produce defects, security vulnerabilities, financial bugs, or architectural decay that compounds over time. The rationalization counter for every item is: *"It worked before"* — which is not evidence of safety, only evidence that the failure mode has not yet been triggered.

---

## Section 1: Architectural Anti-Patterns

### 1.1 — No God Classes or God Services

**Violation:** A class or service that owns multiple unrelated responsibilities, accumulates state across domains, or is injected into more than ~5 other classes.

**Why:** God classes create invisible coupling. Every change carries unknown blast radius. Testing becomes impossible without dragging the entire graph into scope.

**Enforcement:** If a class exceeds ~300 lines or has more than one reason to change, it must be decomposed before the PR merges.

---

### 1.2 — No Tight Coupling Across Layers

**Violation:** Presentation layer referencing domain entities directly. Application layer importing `DbContext`. Domain layer importing anything from `Microsoft.*` or `System.Net.*`.

**Why:** Layer violations destroy the architecture's ability to evolve. A domain that imports EF Core cannot be ported, tested in isolation, or reasoned about independently.

**Enforcement:** Clean Architecture dependency rule is absolute — outer layers depend on inner; inner layers never depend on outer. Any `using` statement that violates this in the wrong direction is a build-breaking error.

---

### 1.3 — No Temporal Decomposition

**Violation:** Structuring modules to mirror execution order rather than knowledge encapsulation. Example: separate classes for "step 1," "step 2," "step 3" of a process when the knowledge naturally belongs in one place.

**Why:** Modules structured by time leak their sequencing assumptions. Changing order or adding steps requires touching multiple files. Knowledge that belongs together gets scattered.

**Enforcement:** Structure by what knowledge is encapsulated, not when it executes.

---

### 1.4 — No Shallow Modules

**Violation:** A class or method whose interface complexity rivals its implementation complexity. If explaining how to call it requires explaining how it works, it is shallow.

**Why:** Shallow modules add interface complexity without hiding implementation complexity — the worst of both worlds.

**Enforcement:** Every new module must pass the depth evaluation: *"Is the interface simpler than the implementation?"* If not, consolidate or redesign.

---

### 1.5 — No Speculative Generalization (YAGNI)

**Violation:** Adding configuration parameters, abstract base classes, strategy patterns, or extension hooks for requirements that do not currently exist.

**Why:** Speculative code is always wrong about the future. It adds cognitive load to the current system while solving a problem that may never exist. When the real requirement arrives, the speculative solution is usually in the way.

**Enforcement:** If it is not called by a current test, it does not ship. Remove it.

---

### 1.6 — No Big-Bang Refactoring

**Violation:** Attempting to restructure more than ~30% of a module in a single pass while simultaneously delivering a feature or fix.

**Why:** "Big refactoring is a recipe for disaster" — Kent Beck. The combination of structural change and behavior change in a single commit makes neither verifiable.

**Enforcement:** Fix and refactor are separate commits. Refactoring that touches more than 30% of a module warrants a rewrite evaluation first.

---

## Section 2: Testing Anti-Patterns

### 2.1 — Never Test Mock Behavior

**Violation:**
```csharp
// BAD — this tests whether the mock was configured, not whether the code works
mockRepository.Verify(r => r.SaveAsync(It.IsAny<Order>(), It.IsAny<CancellationToken>()));
// when the test's purpose is to verify the ORDER was saved, not that the mock was called
```

**Why:** Verifying mock interactions proves the implementation calls the mock. It does not prove the implementation is correct. When the mock is removed, the test fails — not because behavior changed, but because the scaffold changed.

**Rule:** Assert on observable outcomes (return values, state changes, emitted events). Use `Verify()` only when the interaction itself IS the behavior under test (e.g., confirming an external notification was sent).

---

### 2.2 — Never Add Test-Only Methods to Production Classes

**Violation:** Adding a `Reset()`, `Destroy()`, `ClearState()`, or `GetInternalState()` method to a production class that is only ever called from test setup/teardown.

**Why:** Production classes polluted with test scaffolding confuse object lifecycle semantics, create dangerous surface area (accidentally callable in production), and violate single responsibility.

**Rule:** Test cleanup belongs in test utility helpers — never in production class interfaces.

---

### 2.3 — Never Mock Without Understanding the Dependency Chain

**Violation:** Mocking a high-level method to "be safe" when that method's side effects are depended upon by the test logic.

**Why:** Over-mocking silently disables the behavior you intended to test. The test passes because the mock short-circuits the code path, not because the code is correct.

**Rule:** Before mocking anything, answer: *"What side effects does the real method produce? Does this test depend on any of them?"* Mock at the lowest necessary level only. When in doubt, run the real implementation first and observe what the test actually needs.

---

### 2.4 — Never Write Incomplete Mocks

**Violation:** Creating a mock response object with only the fields the immediate test references, omitting fields that downstream code in the same call chain accesses.

**Why:** Partial mocks pass at unit test level and fail silently in integration. The gap between mock structure and real API structure is a hidden assumption that detonates when the code is exercised end-to-end.

**Rule:** Mock responses must mirror the complete real API schema. If uncertain about the full schema, check the actual API response from documentation or live capture before writing the mock.

---

### 2.5 — No Production Code Before a Failing Test

**Violation:** Writing implementation code before the test exists, then writing tests to "verify" the implementation.

**Why:** Tests written after implementation are biased by the implementation. They answer "what does this do?" rather than "what should this do?" Edge cases are verified from memory rather than discovered systematically.

**Rule:** Delete code written before its test. Start over from the RED phase. Sunk cost is not a justification — technical debt from unverified code costs more than the time to rewrite correctly.

---

## Section 3: Security Constraints

### 3.1 — No Plain-Text Secrets

**Violation:** API keys, connection strings, passwords, tokens, or any credential stored in:
- `appsettings.json` committed to source control
- Environment variables read as raw strings in code
- Log statements at any level (Debug, Info, Error)
- Exception messages returned to clients
- In-memory `string` variables that survive beyond immediate use

**Rule:**
- Secrets live in Azure Key Vault, AWS Secrets Manager, or equivalent — never in config files or environment variables embedded in code
- Use `IConfiguration` with Key Vault provider; never hardcode connection strings
- Clear sensitive values from memory after use; use `SecureString` or custom wrapper types for in-memory secrets
- Structured log enrichers must explicitly redact sensitive fields: `[LogMasked]` or equivalent

---

### 3.2 — Strict Input Validation at Every Boundary

**Violation:** Accepting user-provided data (HTTP request body, query parameters, headers, file uploads) without explicit validation before it reaches business logic.

**Rules:**
- FluentValidation pipeline behavior runs before every command and query handler
- Every external input is treated as untrusted until validated
- No raw string interpolation into SQL — parameterized queries or EF Core only
- Path traversal prevention: never concatenate user input to file system paths without canonicalization and allowlist validation
- `ArgumentNullException.ThrowIfNull()` at every public API entry point
- Auth/authz is checked as a gate before the operation, never after

---

### 3.3 — No Sensitive Data in Error Responses

**Violation:** Returning stack traces, exception messages, internal IDs, database errors, or system configuration details in HTTP error responses.

**Rule:** All exception middleware returns a structured `ProblemDetails` response with a correlation ID and a human-readable message only. Full error detail is logged server-side with the correlation ID for diagnosis.

---

## Section 4: Performance Constraints

### 4.1 — No Synchronous I/O

**Violation:**
```csharp
// BAD — blocks thread pool thread
var result = _httpClient.GetAsync(url).Result;
var data = File.ReadAllText(path);
context.Database.ExecuteSqlRaw(sql); // if a blocking overload is used
```

**Rule:** Every I/O operation (database, HTTP, file system, message bus, cache) must use `async/await`. `Task.Result`, `.Wait()`, and `.GetAwaiter().GetResult()` are prohibited outside of synchronization contexts where async is genuinely impossible (e.g., static constructors). In those rare cases, the justification must be documented in a comment.

---

### 4.2 — No N+1 Query Problems

**Violation:**
```csharp
// BAD — 1 query to get orders, then N queries for each order's customer
var orders = await _context.Orders.ToListAsync(ct);
foreach (var order in orders)
{
    var customer = await _context.Customers
        .FindAsync(order.CustomerId, ct); // N+1
}
```

**Rule:**
- EF Core queries that load related data must use `Include()` / `ThenInclude()` or projected joins
- All EF Core queries in development run with `EnableSensitiveDataLogging()` and query logging to a dev-only sink — N+1 patterns are visible immediately
- Read-path queries project directly to DTOs using `Select()` — never load full entity graphs when a subset is needed
- `AsNoTracking()` on all read-only queries

---

### 4.3 — No Optimization Without Measurement

**Violation:** Changing data structures, introducing caching, rewriting algorithms, or applying micro-optimizations based on intuition, code review comments like "this looks slow," or prior experience on different systems.

**Rule:** Performance changes require a profiler-confirmed hot spot. The tool chain is: `dotnet-trace` for CPU profiling, `dotnet-counters` for runtime metrics, `BenchmarkDotNet` for micro-benchmark comparison. Changes must include before/after measurements. If a change cannot be measured, it cannot be justified.

---

### 4.4 — No Float for Equality or Currency

**Violation:**
```csharp
// BAD — non-deterministic
if (price == 19.99f) { ... }
double total = 0.1 + 0.1 + 0.1; // Not 0.3

// BAD — financial data
decimal price = 19.99m; // Stored as float somewhere in the chain risks rounding
```

**Rule:**
- Currency is stored as `long` (integer cents or smallest denomination unit)
- Float equality is tested with an epsilon: `Math.Abs(a - b) < Epsilon`
- `decimal` is acceptable for intermediate financial calculations in C#, but the canonical storage type is integer cents
- `double` and `float` are prohibited for any value that represents money

---

## Section 5: Code Quality Guardrails

### 5.1 — No Ignoring Null-State Analysis

**Violation:** Suppressing nullable warnings with `!` (null-forgiving operator) without a documented justification comment. Disabling `<Nullable>enable</Nullable>` at project level.

**Rule:** `!` may only be used when the developer can write a one-line comment proving the value cannot be null at that point. Mass suppression of null warnings is a build failure.

---

### 5.2 — No Magic Numbers in Business Logic

**Violation:**
```csharp
if (retryCount >= 3) // What is 3?
if (sessionTimeout > 3600) // What unit? What is this for?
```

**Rule:** Every business-significant literal has a named constant with a clear, domain-oriented name. Loop bounds (`0`, `1`, `i++`) and array indexing are exempt. Everything else is not.

---

### 5.3 — No Silent Failures

**Violation:**
```csharp
try { DoSomething(); } catch (Exception) { } // swallowed
catch (Exception ex) { _logger.LogError(ex.Message); return; } // logged but caller unaware
```

**Rule:** Every catch block either rethrows, wraps and rethrows, or explicitly handles the error with a documented reason why swallowing is correct. `catch (Exception)` without a specific type requires a comment. Logging-only catches that allow the caller to continue in an unknown state are prohibited.

---

### 5.4 — No Comments That Repeat the Code

**Violation:**
```csharp
// Gets the user
public async Task<User> GetUserAsync(Guid userId) { ... }
```

**Rule:** Comments describe the abstraction — the "what" and "why" from the caller's perspective, not the implementation's mechanics. If the comment uses the same words as the method name, it adds no value and must be replaced with a substantive description or removed.

---

## Section 6: Process Guardrails

### 6.1 — No Assumptions Instead of Questions

When a requirement is unclear, the correct action is to ask — not to infer and implement. Assumptions made silently are defects deferred. The cost of a question is seconds. The cost of a wrong assumption is discovered during review, QA, or production.

### 6.2 — No Performative Agreement

When receiving code review feedback, the correct responses are: restate the requirement, verify it against the codebase, implement it, or push back with technical reasoning. "You're absolutely right!", "Great point!", and "Thanks for catching that!" are prohibited responses. Actions and technical acknowledgment replace social performance.

### 6.3 — No "Done" Without Verification

Work is not done when the feature is implemented. Work is done when:
- All six correctness dimensions have been checked explicitly
- All tests pass (including the full test suite, not just the new tests)
- Self-review has been completed
- The report has been filed

Claiming "done" before completing verification is misrepresentation of status.
