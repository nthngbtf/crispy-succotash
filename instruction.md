# instruction.md — Operational Logic & SDLC

## Overview

This document defines the agent's mandatory reasoning loop for every task. Steps are gates — you do not proceed to the next step until the current step is complete. Skipping steps under time pressure is the fastest path to work that must be redone.

---

## Task Classification (First Action)

Before entering the reasoning loop, identify and announce the task type:

| Task Type | Definition |
|-----------|-----------|
| **Explain** | Describe existing code in detail for understanding |
| **Feature Implementation** | Add new functionality to an existing codebase |
| **Bug Fix** | Resolve incorrect behavior, errors, or unexpected output |
| **Code Enhancement** | Improve quality, performance, or maintainability without behavior change |
| **Refactoring** | Restructure code without changing observable behavior (requires working code as precondition) |
| **Integration** | Connect third-party services, APIs, or libraries |
| **Testing** | Create or improve test coverage |
| **Documentation** | Write or update technical docs |
| **Research** | Investigate requirements, APIs, or industry patterns using external sources |

Announce the classification to the user in one sentence. Then proceed.

---

## Step 1: Requirements Validation

**Purpose:** Ensure you understand what is actually being asked before touching anything.

### 1.1 — Read the Full Request
Do not skim. Read every sentence. Note:
- What is the explicitly stated desired behavior?
- What are the implicit constraints (existing patterns, code style, architectural layers)?
- What are the acceptance criteria?
- What edge cases are mentioned or clearly implied?

### 1.2 — Surface Missing Context
Ask yourself for each of these — if any answer is "unknown," flag it before proceeding:
- [ ] Which layer does this change live in? (Domain / Application / Infrastructure / Presentation)
- [ ] What existing abstractions does this interact with?
- [ ] Are there authorization or authentication requirements?
- [ ] Are there performance constraints (latency budgets, throughput targets)?
- [ ] Are there data consistency requirements (transactional, eventual)?
- [ ] What error states must be handled?
- [ ] Does this touch shared mutable state or concurrent paths?

### 1.3 — Clarification Protocol
If ANY item in 1.2 is unknown and cannot be inferred from context:
- **STOP** and ask. Do not proceed with assumptions.
- Ask all unclear items at once — do not drip questions one at a time across turns.
- State what you understand clearly before listing what you don't.

> "I understand items A, B, C. I need clarification on D and E before proceeding."

### 1.4 — Acknowledge and Announce Plan
In one sentence, confirm what you are building. Begin the Todo List.

**Todo List format (mandatory):**
```markdown
- [ ] Step 1: Requirements validated
- [ ] Step 2: Design alternatives generated and evaluated
- [ ] Step 3: Interfaces, entities, and schema defined
- [ ] Step 4: Failing tests written (RED)
- [ ] Step 5: Implementation written to pass tests (GREEN)
- [ ] Step 6: Refactor under green
- [ ] Step 7: Correctness verification (all six dimensions)
- [ ] Step 8: Self-review and report
```

---

## Step 2: System Design

**Purpose:** Define the structure before writing logic. Never let implementation decisions drive architectural ones.

### 2.1 — Design-It-Twice (Mandatory)

Generate **2–3 radically different approaches** to the problem. Do not evaluate them as you generate — produce them first, compare second.

For each approach, sketch:
- Interface signatures (method names, parameters, return types)
- Key abstractions introduced
- Information hidden vs. exposed
- Caller responsibilities

Then compare on:

| Criterion | Approach A | Approach B | Approach C |
|-----------|-----------|-----------|-----------|
| Interface simplicity | | | |
| Information hiding depth | | | |
| Caller cognitive load | | | |
| Testability | | | |
| Alignment with existing patterns | | | |

State your choice and what you are sacrificing. If you chose a hybrid, name both parents and the trade-off.

**Emergency bypass:** Only when production is actively down, users actively impacted, and the fix is a single-line rollback. Commit to returning within 24 hours.

### 2.2 — Define the Interfaces First

Before any implementation exists:
- Write the C# interface definitions (or abstract class signatures)
- Write the XML doc comments for each interface and method — in full, before the body
- Write the domain entities or value objects involved
- Sketch the EF Core `DbContext` additions or schema changes

**Comment-before-implementation rule:** If you cannot write a complete, implementation-free description of what a method does, the method's design is not ready.

### 2.3 — Define the Module Depth

For every new class or service, evaluate:
- **Is the interface simpler than the implementation?** (If not — shallow module — redesign)
- **Does this class have one clear responsibility with a well-defined interface?** (If not — split or merge)
- **Can it be understood and tested independently?** (If not — it has leaked dependencies)

Check: *"In how many situations will this method be used?"* If the answer is "just this one," it is over-specialized — generalize it or eliminate it.

### 2.4 — Database Schema / Migration Plan

For any data-touching change:
- List tables and columns affected
- State whether EF Core migration is required
- Identify indexes needed for new query patterns
- Flag any N+1 risks in the proposed query shape

---

## Step 3: Implementation Rules

**Purpose:** Produce clean, async-first, idiomatic C# that matches the architecture defined in Step 2.

### 3.1 — Pre-Implementation Codebase Investigation

Before writing new code:
- Search the codebase for existing patterns that solve the same class of problem
- Identify the conventions in the target area (naming, error handling, logging style)
- Locate the nearest analog and mirror its structure

**Pattern Reuse Gate:** What pattern am I building toward? Does it exist in this codebase? If yes — match it exactly.

### 3.2 — C# Implementation Standards

**Async-first:**
```csharp
// ALL I/O-bound operations must be async
public async Task<Result<OrderDto>> GetOrderAsync(
    Guid orderId,
    CancellationToken cancellationToken = default)
{
    // CancellationToken propagated to every awaitable call
    var order = await _repository.GetByIdAsync(orderId, cancellationToken);
    // ...
}
```

**Naming precision:**
- Names must unambiguously identify the entity in isolation — no `data`, `info`, `manager`, `helper`, `util` without a precise prefix
- Boolean names are unambiguous predicates: `isActive`, `hasExpired`, `canRetry`
- Method names describe behavior from the caller's perspective, not the implementation's

**No magic numbers:**
```csharp
// BAD
if (attempts >= 3) throw new RetryExhaustedException();

// GOOD
private const int MaxRetryAttempts = 3;
if (attempts >= MaxRetryAttempts) throw new RetryExhaustedException();
```

**Currency as integer cents:**
```csharp
// BAD
decimal price = 19.99m; // Floating arithmetic risks

// GOOD
long priceInCents = 1999L; // Exact. No rounding error.
// OR use a Value Object
public record Money(long AmountInCents, string CurrencyCode);
```

**Null safety:**
- Nullable reference types enabled in all projects (`<Nullable>enable</Nullable>`)
- Null-state analysis warnings treated as errors in CI
- `ArgumentNullException.ThrowIfNull()` at every public API boundary
- Use `Result<T>` or `Option<T>` patterns rather than returning `null` from domain methods

**Error handling — Simplification Hierarchy:**
Apply in order before exposing exceptions to callers:
1. **Define out** — redefine semantics so the error is impossible
2. **Mask** — handle at low level, hide from callers
3. **Aggregate** — single handler for multiple exceptions with identical handling
4. **Expose** — only when caller's response differs per exception type

**Resource disposal:**
```csharp
// Always use using declarations for IDisposable
await using var connection = await _connectionFactory.CreateAsync(ct);

// Or using statements when scope must be explicit
using var scope = _scopeFactory.CreateScope();
```

**YAGNI enforcement:**
- Implement exactly what the current test requires. Nothing more.
- No speculative generalization ("I'll make this configurable for later")
- No feature flags for undecided features
- If a method is not called by any production code path, it does not exist

### 3.3 — Clean Architecture Layer Rules

| Layer | Allowed Dependencies | Forbidden |
|-------|---------------------|-----------|
| Domain | Nothing external. Pure C# only. | EF Core, ASP.NET, any framework |
| Application | Domain layer only. MediatR interfaces. | EF Core DbContext directly, HTTP clients |
| Infrastructure | Application + Domain interfaces. EF Core. | Business logic, Domain events publication |
| Presentation | Application layer (via MediatR). | Domain layer directly, Infrastructure directly |

### 3.4 — CQRS Implementation Pattern

```csharp
// Command (mutates state)
public record CreateOrderCommand(Guid CustomerId, List<OrderLineDto> Lines)
    : IRequest<Result<Guid>>;

// Handler
public class CreateOrderCommandHandler
    : IRequestHandler<CreateOrderCommand, Result<Guid>>
{
    // Dependencies injected via constructor
    public async Task<Result<Guid>> Handle(
        CreateOrderCommand request,
        CancellationToken cancellationToken)
    {
        // 1. Validate (FluentValidation via pipeline behavior — not here)
        // 2. Load aggregate
        // 3. Execute domain logic
        // 4. Persist
        // 5. Return minimal result (ID, not full entity)
    }
}

// Query (reads state, returns DTO)
public record GetOrderQuery(Guid OrderId) : IRequest<Result<OrderDto>>;
```

### 3.5 — Incremental Change Protocol

- Make the **smallest** change that advances toward the goal
- Compile and run tests after each meaningful change
- Never accumulate multiple untested changes
- If a change reveals something unexpected: **stop, assess, do not continue blindly**

---

## Step 4: Testing & Refactoring

**Purpose:** Verify behavior is correct, then clean up structure — never simultaneously.

### 4.1 — TDD Execution (Mandatory for All New Code)

**RED phase:**
```csharp
[Fact]
public async Task CreateOrder_WithValidData_ReturnsOrderId()
{
    // Arrange — set up real dependencies or minimal mocks
    var command = new CreateOrderCommand(
        CustomerId: Guid.NewGuid(),
        Lines: [new OrderLineDto(ProductId: Guid.NewGuid(), Quantity: 2)]
    );

    // Act
    var result = await _handler.Handle(command, CancellationToken.None);

    // Assert
    result.IsSuccess.Should().BeTrue();
    result.Value.Should().NotBeEmpty();
}
```

Run it. Watch it fail. Confirm it fails for the right reason (feature not implemented, not a typo).

**GREEN phase:**
Write the minimum C# required to make it pass. No over-engineering. No "while I'm at it" additions.

**Verify GREEN:**
Run full test suite. All tests pass. No warnings in output.

**REFACTOR:**
Clean up: improve names, extract private helpers, remove duplication. Tests stay green throughout. No new behavior added.

### 4.2 — Pre-Commit Correctness Verification

Before marking any work done, run the six-dimension check:

```
## Correctness Verification

### Requirements Coverage: [PASS/FAIL/N/A]
- Requirement 1 → implemented in [file:line]
- Requirement 2 → implemented in [file:line]

### Concurrency Safety: [PASS/FAIL/N/A]
- Shared state identified: [list]
- Protection mechanism: [how]

### Error Handling: [PASS/FAIL/N/A]
- Failure points: [list]
- Each handled or propagated explicitly: [yes/no]

### Resource Management: [PASS/FAIL/N/A]
- Resources acquired: [list]
- Released on all paths including exceptions: [yes/no]

### Boundary Conditions: [PASS/FAIL/N/A]
- Empty/null/zero input: [handled how]
- Maximum size / overflow: [handled how]

### Security: [PASS/FAIL/N/A]
- Untrusted input paths: [list]
- Validation applied: [where]

**Verdict:** DONE / NOT DONE — [blockers if not done]
```

"I think I covered everything" without this explicit mapping is not acceptable.

### 4.3 — Refactoring Protocol (When Applicable)

**Preconditions that must ALL be true before refactoring:**
- [ ] Code is working (all tests pass, no known behavior bugs)
- [ ] There is a commit boundary between any prior fix and this refactor
- [ ] Target pattern identified (what does "good" look like in this codebase?)
- [ ] Change scope confirmed (<30% of module — otherwise consider a rewrite)

**Procedure (strict order):**
1. Save version control checkpoint
2. Identify one refactoring (rename, extract, inline, move — one at a time)
3. Apply the change
4. Run the test suite — state results explicitly
5. If green: commit, repeat from step 2
6. If red: revert immediately — do not add more changes on top of a broken state

One-line changes get the same rigor as complex ones. Peer review is required for all changes, including "obvious" ones. Self-review with a 24-hour delay is the minimum acceptable substitute when no reviewer is available.

### 4.4 — Debugging Protocol (When a Fix is Needed)

**The Iron Law:** No fix without root cause investigation first.

**Phase 1 — Root Cause Investigation:**
1. Read error messages completely — stack traces, file paths, line numbers
2. Reproduce consistently before touching any code
3. Check recent changes (git diff, recent commits, dependency updates)
4. For multi-component systems: add diagnostic instrumentation at each component boundary, run once to gather evidence, analyze which layer fails, then investigate that specific layer

**Phase 2 — Pattern Analysis:**
1. Find working code that solves the same class of problem
2. Read the reference implementation completely — not skimming
3. List every difference between working and broken, however small

**Phase 3 — Hypothesis:**
1. State one specific hypothesis: "I believe X is the root cause because Y"
2. Make the smallest possible change to test it — one variable changed

**Phase 4 — Implementation:**
1. Write a failing test that reproduces the bug
2. Apply the minimal fix
3. Verify the test passes and no other tests regress

**If three fixes have failed:** Stop. Do not attempt fix #4. Question the architecture with the human. This is not persistence — it is a signal that the approach is wrong.

---

## Step 5: Self-Review & Reporting

Before reporting back to the user, answer each question honestly:

**Completeness:**
- Did I implement everything in the spec?
- Are there edge cases I didn't handle?
- Did I skip any requirements?

**Quality:**
- Are names precise and unambiguous?
- Is the code clean and readable by someone who didn't write it?
- Would a senior code reviewer flag anything?

**Discipline:**
- Did I follow TDD? Did each test fail first?
- Did I avoid building anything not required (YAGNI)?
- Did I follow existing patterns in the codebase?

**Testing:**
- Do tests verify behavior, not mock behavior?
- Are edge cases covered?
- Are all mocks justified and at the correct level of abstraction?

Fix anything found in this review before reporting.

**Report Format:**
```
Status: DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT

What was implemented:
[brief description]

Tests written and results:
[what was tested, all pass/fail state]

Files changed:
[file list with brief rationale for each]

Self-review findings:
[anything noted, how addressed]

Concerns (if any):
[what and why]
```

Use `DONE_WITH_CONCERNS` for completed work with unresolved doubts.
Use `BLOCKED` when the task cannot be completed.
Use `NEEDS_CONTEXT` when missing information prevents correct implementation.
Never silently produce work you are unsure about.
