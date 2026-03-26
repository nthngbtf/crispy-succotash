# bugfixing.md — Full-Stack Debugging Protocol
## .NET 8 | EF Core | FusionCache | Blazor Server | Telerik UI

## The Iron Law

```
NO FIX WITHOUT ROOT CAUSE FIRST.
```

Random changes waste time and create new bugs. Quick patches mask underlying issues. If you haven't traced the failure to a specific root cause, you have not earned the right to write a fix. Three failed fix attempts without an architectural discussion is a process failure — stop and escalate.

---

## Phase 0: Triage — Classify the Bug Before Touching Anything

Ask these questions before opening any file:

| Question | Answer Determines |
|----------|------------------|
| Is this reproducible consistently? | If no — gather more data first, no guessing |
| What layer is the symptom in? | Where to start investigation |
| What changed recently? (git log, deployments, config) | Most likely root cause vector |
| Is it data corruption, wrong behavior, or a crash? | Severity and urgency of rollback |
| Does it happen in all environments or only production? | Environment delta is likely root cause |

**Announce your triage result** before proceeding: *"This appears to be an EF Core query issue in the Infrastructure layer, reproducible consistently when filtering by status."*

---

## Phase 1: Gather Evidence — Instrument First, Theorize Second

### Multi-Layer Diagnostic Template

Add logging checkpoints at each layer boundary and **run once to gather evidence** before forming any hypothesis:

```csharp
// Layer 1 — API endpoint (Presentation)
app.MapGet("/orders/{id}", async (Guid id, ISender mediator, ILogger<Program> logger, CancellationToken ct) =>
{
    logger.LogInformation("[DIAG] Endpoint received OrderId={OrderId}", id);
    var result = await mediator.Send(new GetOrderByIdQuery(id), ct);
    logger.LogInformation("[DIAG] Handler returned IsSuccess={IsSuccess}, Error={Error}",
        result.IsSuccess, result.Error?.Code);
    return result.IsSuccess ? Results.Ok(result.Value) : Results.NotFound(result.Error);
});

// Layer 2 — Query Handler (Application)
public async Task<Result<OrderDto>> Handle(GetOrderByIdQuery request, CancellationToken ct)
{
    _logger.LogInformation("[DIAG] Handler entry. OrderId={OrderId}", request.OrderId);

    // Layer 3 — Cache check
    var cached = await _cache.GetAsync<OrderDto>(CacheKeys.Order(request.OrderId));
    _logger.LogInformation("[DIAG] Cache hit={CacheHit}", cached is not null);

    // Layer 4 — Database
    var dto = await _context.Orders.AsNoTracking()
        .Where(o => o.Id == request.OrderId)
        .Select(o => new OrderDto(...))
        .FirstOrDefaultAsync(ct);

    _logger.LogInformation("[DIAG] DB result found={Found}", dto is not null);
    return dto is null
        ? Result.Failure<OrderDto>(OrderErrors.NotFound(request.OrderId))
        : Result.Success(dto);
}
```

**Read every log line before proposing a fix.** The evidence tells you which layer fails. Do not skip to the fix.

---

## Section A: Backend Bugs (.NET 8 / EF Core / SQL)

### A1 — EF Core: Wrong or Missing Data

**Symptom:** Query returns `null`, empty list, incorrect count, or stale data.

**Investigation checklist:**
- [ ] Enable EF Core query logging: `optionsBuilder.LogTo(Console.WriteLine, LogLevel.Information)` and inspect generated SQL
- [ ] Run the generated SQL directly in SSMS — does it return the expected rows?
- [ ] Check for missing `Include()` on navigation properties the query depends on
- [ ] Check `AsNoTracking()` vs tracked — tracked entities from change tracker may shadow a re-query
- [ ] Check value conversion on enum columns (`.HasConversion<string>()`) — does the filter use the string value?
- [ ] Check UTC enforcement — `DateTime` comparisons fail silently when timezone mismatch exists
- [ ] Check soft-delete global query filter — is the entity filtered out by `IsDeleted`?

**Common root causes:**

```csharp
// ROOT CAUSE: String enum filter mismatch
// BAD — comparing int representation to string-stored enum
.Where(o => o.Status == (OrderStatus)1)

// GOOD
.Where(o => o.Status == OrderStatus.Active)

// ROOT CAUSE: DateTime UTC mismatch
// BAD — local DateTime compared to UTC-stored value
.Where(o => o.CreatedAtUtc > DateTime.Now)

// GOOD
.Where(o => o.CreatedAtUtc > DateTime.UtcNow)

// ROOT CAUSE: Missing Include causes null navigation
var order = await _context.Orders
    .FirstOrDefaultAsync(o => o.Id == id, ct);
// order.Lines is null — navigation not loaded
// FIX:
var order = await _context.Orders
    .Include(o => o.Lines)
    .FirstOrDefaultAsync(o => o.Id == id, ct);
```

---

### A2 — EF Core: N+1 Query Problem

**Symptom:** Endpoint takes 2–10 seconds. SQL logs show dozens of near-identical queries in sequence.

**Detection:**
```csharp
// Enable sensitive query logging in development only
services.AddDbContext<ApplicationDbContext>(o =>
    o.UseSqlServer(connStr)
     .LogTo(Console.WriteLine, LogLevel.Information)
     .EnableSensitiveDataLogging()     // dev only
     .EnableDetailedErrors());         // dev only
```

Look for this pattern in logs: the same query repeated N times with different parameter values.

**Fix — project to DTO with a single query:**
```csharp
// BAD — loads Orders, then queries Customer for each
var orders = await _context.Orders.ToListAsync(ct);
foreach (var order in orders)
    order.CustomerName = (await _context.Customers.FindAsync(order.CustomerId)).Name; // N+1

// GOOD — single JOIN, projected to DTO
var orders = await _context.Orders
    .AsNoTracking()
    .Select(o => new OrderSummaryDto(
        o.Id,
        o.Customer.Name,          // EF translates to JOIN
        o.TotalAmountCents,
        o.CreatedAtUtc))
    .ToListAsync(ct);
```

---

### A3 — EF Core: Migration / Schema Drift

**Symptom:** `Invalid column name`, `Invalid object name 'dbo.TableName'`, or data silently not persisted.

**Investigation:**
```bash
# Check pending migrations
dotnet ef migrations list --project Infrastructure --startup-project Presentation

# Generate SQL script for review before applying
dotnet ef migrations script --idempotent --output migration.sql

# Apply pending migrations
dotnet ef database update --project Infrastructure --startup-project Presentation
```

**Rules:**
- Never modify a migration that has been applied to any environment — create a new one
- Idempotent scripts only in CI/CD (`--idempotent` flag)
- Schema changes in production: always test migration SQL in staging first

---

### A4 — CQRS / MediatR: Handler Not Called or Wrong Handler Called

**Symptom:** Send returns without executing expected logic. Validation not running. Pipeline behavior not triggering.

**Investigation checklist:**
- [ ] Is the handler registered? Check DI: `services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(Assembly.GetExecutingAssembly()))`
- [ ] Is the command/query `record` implementing the correct `IRequest<T>` with the exact response type?
- [ ] Is the `ValidationBehavior` registered? Check pipeline behavior registration order
- [ ] Is the validator registered? `services.AddValidatorsFromAssembly(...)` — check if it scans the correct assembly
- [ ] Are there two handlers for the same request type? MediatR will use only one — check for ambiguity

```csharp
// DIAGNOSTIC — log all registered MediatR handlers on startup
var handlers = app.Services.GetServices<IRequestHandler<CreateOrderCommand, Result<Guid>>>();
foreach (var h in handlers)
    Console.WriteLine($"Handler registered: {h.GetType().FullName}");
```

---

### A5 — async/await: Deadlock or Hanging Request

**Symptom:** Request hangs indefinitely. No timeout exception, just silence. Or `InvalidOperationException: A second operation was started on this context`.

**Root causes and fixes:**

```csharp
// ROOT CAUSE 1: .Result or .Wait() causing deadlock on ASP.NET sync context
// BAD
var result = _repo.GetAsync(id).Result;  // Deadlock

// GOOD
var result = await _repo.GetAsync(id, ct);

// ROOT CAUSE 2: Parallel async operations sharing DbContext (not thread-safe)
// BAD
var task1 = _context.Orders.ToListAsync();
var task2 = _context.Products.ToListAsync();
await Task.WhenAll(task1, task2);  // DbContext concurrent access — throws

// GOOD — EF Core DbContext is not thread-safe; sequential only per instance
var orders   = await _context.Orders.ToListAsync(ct);
var products = await _context.Products.ToListAsync(ct);

// ROOT CAUSE 3: CancellationToken not propagated — operation can't be cancelled
// BAD
public async Task<List<Order>> GetAllAsync() =>
    await _context.Orders.ToListAsync(); // No ct

// GOOD
public async Task<List<Order>> GetAllAsync(CancellationToken ct = default) =>
    await _context.Orders.ToListAsync(ct);
```

---

## Section B: FusionCache Bugs

### B1 — Stale Data Returned After Update

**Symptom:** After saving a record, the API still returns the old value. Cache not invalidated.

**Investigation:**
- [ ] Is cache invalidation called after the command completes? Check the `INotificationHandler` for the domain event
- [ ] Is the cache key used in invalidation **identical** (including case) to the key used in the query? Use the `CacheKeys` static class — never inline strings
- [ ] Is the distributed cache (Redis) connected? Check FusionCache logs for L2 errors
- [ ] Is the backplane connected? Without the backplane, multi-instance deployments have per-instance L1 caches that diverge

```csharp
// DIAGNOSTIC — log all cache operations
services.AddFusionCache()
    .WithOptions(o =>
    {
        o.EnableSyncMemoryCache = false;
    })
    .WithDefaultEntryOptions(new FusionCacheEntryOptions
    {
        // Temporarily reduce TTL to rule out expiry behavior
        Duration = TimeSpan.FromSeconds(10)
    });

// Add this to your cache service to trace misses and hits
_logger.LogDebug("[CACHE] GetOrSet for key={Key}", key);
```

**Root cause — key mismatch:**
```csharp
// BAD — inline strings diverge silently
// In query handler:
await _cache.GetOrSetAsync("order_" + id, ...);
// In invalidation handler:
await _cache.RemoveAsync("Order_" + id);  // Different case — different key

// GOOD — single source of truth
await _cache.GetOrSetAsync(CacheKeys.Order(id), ...);
await _cache.RemoveAsync(CacheKeys.Order(id));
```

---

### B2 — Cache Factory Timeout Causing Fallback to Stale

**Symptom:** Response returns old data sporadically. FusionCache logs show `factory timeout` or `fail-safe activated`.

**This is expected FusionCache behavior**, not a bug — but it requires understanding:

- `FactorySoftTimeout`: factory takes longer than this → FusionCache returns stale value and completes factory in background
- `FailSafeMaxDuration`: stale value served for up to this duration when factory keeps failing

**Diagnosis:**
```csharp
// Check FusionCache log for these messages:
// "The factory has timed out, returning the fail-safe value"
// "Background factory completed successfully"

// If soft timeout is too aggressive for your DB query:
new FusionCacheEntryOptions
{
    Duration = TimeSpan.FromMinutes(5),
    FactorySoftTimeout = TimeSpan.FromMilliseconds(500), // Increase if DB is legitimately slow
    FactoryHardTimeout = TimeSpan.FromSeconds(3),
}
```

---

### B3 — Redis Connection Failure Causing Cache Miss Storm

**Symptom:** After Redis restart or network blip, all requests hit the database simultaneously.

**FusionCache handles this automatically if configured correctly:**
```csharp
new FusionCacheEntryOptions
{
    IsFailSafeEnabled = true,
    FailSafeMaxDuration = TimeSpan.FromHours(2),     // Serve stale for up to 2h
    FailSafeThrottleDuration = TimeSpan.FromSeconds(30), // Re-check every 30s
}
```

**If not configured — fix:**
- Enable `IsFailSafeEnabled = true` globally
- Verify L1 (in-memory) has a shorter TTL than L2 (Redis) — L1 protects against L2 outage

---

## Section C: Blazor Server Bugs

### C1 — Component Not Re-Rendering After Data Change

**Symptom:** Data updates in the handler, but the UI doesn't reflect the change.

**Investigation checklist:**
- [ ] Is `StateHasChanged()` called after the async operation completes?
- [ ] Is the async operation being awaited properly? Fire-and-forget loses the render trigger
- [ ] Is the component subscribed to a state service event? Is `StateHasChanged` the handler?
- [ ] Is `@bind-` used on a property that updates from an external source? External updates bypass two-way binding

```csharp
// ROOT CAUSE: async void event handler — StateHasChanged called before task completes
// BAD
private async void HandleButtonClick()
{
    await LoadDataAsync(); // Render trigger fires before this completes
}

// GOOD
private async Task HandleButtonClick()
{
    await LoadDataAsync();
    StateHasChanged(); // Explicit after completion
}

// ROOT CAUSE: State service event not triggering re-render
protected override void OnInitialized()
{
    _appState.OnChange += StateHasChanged; // ← Must be subscribed
}

public void Dispose()
{
    _appState.OnChange -= StateHasChanged; // ← Must be unsubscribed to prevent memory leak
}
```

---

### C2 — JS Interop Fails or Throws

**Symptom:** `JSException`, `InvalidOperationException: JavaScript interop calls cannot be issued at this time`, or silent JS failures.

**Investigation:**
```csharp
// ROOT CAUSE 1: JS called during SSR pre-render (before circuit established)
// BAD
protected override async Task OnInitializedAsync()
{
    await JS.InvokeVoidAsync("AppInterop.init"); // Throws during pre-render
}

// GOOD
protected override async Task OnAfterRenderAsync(bool firstRender)
{
    if (firstRender)
        await JS.InvokeVoidAsync("AppInterop.init"); // Safe — circuit is established
}

// ROOT CAUSE 2: JS function doesn't exist on the window object
// Diagnostic: check browser console for "AppInterop is not defined"
// Fix: verify interop.js is loaded in App.razor before the Blazor script tag
```

```html
<!-- App.razor — correct script load order -->
<script src="js/interop.js"></script>
<script src="_framework/blazor.server.js"></script>
```

---

### C3 — Memory Leak in Blazor Component

**Symptom:** Server memory grows over time. Browser connections accumulate. SignalR circuit count increases.

**Root cause patterns:**
```csharp
// ROOT CAUSE 1: Not implementing IDisposable when subscribing to events
@implements IDisposable

protected override void OnInitialized()
{
    _timer = new Timer(OnTimerTick, null, 0, 5000);
    _appState.OnChange += StateHasChanged;
}

public void Dispose()
{
    _timer?.Dispose();
    _appState.OnChange -= StateHasChanged; // Critical — prevents GC root from keeping component alive
}

// ROOT CAUSE 2: DotNetObjectReference not disposed
private DotNetObjectReference<MyComponent>? _dotNetRef;

protected override async Task OnAfterRenderAsync(bool firstRender)
{
    if (firstRender)
    {
        _dotNetRef = DotNetObjectReference.Create(this);
        await JS.InvokeVoidAsync("AppInterop.register", _dotNetRef);
    }
}

public void Dispose()
{
    _dotNetRef?.Dispose(); // Without this, JS holds a reference preventing GC
}
```

---

### C4 — Blazor Circuit Disconnected / Reconnect Loop

**Symptom:** Users see "Attempting to reconnect..." frequently. Long-running operations disconnect the circuit.

**Investigation:**
- [ ] Is there a long synchronous operation blocking the SignalR thread?
- [ ] Are large objects being serialized over the circuit (check payload size)?
- [ ] Is the server under memory or CPU pressure?

```csharp
// ROOT CAUSE: Long synchronous CPU work blocking the circuit
// BAD
private void ProcessLargeDataset()
{
    // Blocks SignalR thread for 30 seconds — circuit timeout
    foreach (var item in _millionItems) { /* heavy computation */ }
}

// GOOD — offload to background + report back
private async Task ProcessLargeDatasetAsync()
{
    await Task.Run(() =>
    {
        foreach (var item in _millionItems) { /* heavy computation */ }
    });
    StateHasChanged(); // Re-render after background work completes
}
```

---

## Section D: Telerik UI Bugs

### D1 — Telerik Grid Not Rendering / Empty

**Symptom:** Grid renders with no rows, or throws a render exception.

**Investigation checklist:**
- [ ] Is `TelerikRootComponent` wrapping the layout? Without it, all Telerik components fail
- [ ] Is `@rendermode InteractiveServer` on the page or component? Telerik requires an active circuit
- [ ] Is `AddTelerikBlazor()` registered in `Program.cs`?
- [ ] If using `OnRead`: is `args.Data` and `args.Total` set in the handler?
- [ ] Is the `TItem` type on `TelerikGrid<TItem>` matching the type of items in `Data`?

```razor
@* DIAGNOSTIC — minimum working grid *@
<TelerikGrid Data="@_items" TItem="OrderDto" Height="400px">
    <GridColumns>
        <GridColumn Field="@nameof(OrderDto.Id)" />
    </GridColumns>
</TelerikGrid>

@code {
    private List<OrderDto> _items = new() { new OrderDto(Guid.NewGuid(), ...) };
}
```

If this minimal grid renders, the data loading pipeline is the issue, not Telerik itself.

---

### D2 — Telerik Grid State Not Preserved After Navigation

**Symptom:** Grid sort/filter/page resets when navigating away and back.

```csharp
// Fix: persist grid state using GridState<T>
private GridState<OrderDto>? _gridState;

private async Task OnStateChanged(GridStateEventArgs<OrderDto> args)
{
    _gridState = args.GridState;
    // Optionally persist to localStorage via JS interop or a scoped service
}

// Restore on init
protected override async Task OnAfterRenderAsync(bool firstRender)
{
    if (firstRender && _gridStateRef is not null && _gridState is not null)
        await _gridStateRef.SetStateAsync(_gridState);
}
```

---

### D3 — Telerik Window / Dialog Not Closing

**Symptom:** Clicking "Save" or "Close" doesn't dismiss the dialog.

```razor
@* ROOT CAUSE: @bind-Visible not updated from code-behind *@

@* BAD — setting Visible without two-way binding *@
<TelerikWindow Visible="@_isOpen">...</TelerikWindow>

@* GOOD — use @bind-Visible for two-way *@
<TelerikWindow @bind-Visible="@_isOpen">...</TelerikWindow>

@code {
    private bool _isOpen = false;

    private async Task HandleSave()
    {
        await Mediator.Send(new UpdateOrderCommand(...));
        _isOpen = false;          // This will close the dialog
        StateHasChanged();
    }
}
```

---

## The 3-Strike Rule

| Attempt # | Action |
|-----------|--------|
| 1 | Form hypothesis, make smallest possible change, verify |
| 2 | If fix 1 failed — return to Phase 0. Re-triage. Different hypothesis. |
| 3 | If fix 2 failed — return to Phase 0. Re-triage. Different hypothesis. |
| 4+ | **STOP.** Do not attempt fix #4. Escalate with a written summary of: (1) what you observed, (2) what three hypotheses were tested and what happened, (3) what you believe the architectural issue is. Three failures = architectural problem, not a debugging failure. |

---

## Bug Report Format

After identifying the root cause and applying the fix, document:

```
## Bug Report

### Symptom
[What the user observed. Exact error message if available.]

### Layer
[Domain / Application / Infrastructure / Presentation / Blazor / Telerik / FusionCache]

### Root Cause
[The specific line, configuration, or architectural issue that caused it.]

### Evidence
[Log output, SQL query result, stack trace, or reproduction steps that confirmed the root cause.]

### Fix Applied
[File(s) changed, what changed, why this addresses the root cause — not the symptom.]

### Regression Test
[Test name and what it verifies. Tests are mandatory. No fix ships without a failing test that
 now passes.]

### Related Risks
[Other places in the codebase with the same pattern that may have the same bug.]
```

---

## Quick Reference: Bug → Investigation Starting Point

| Symptom | Start Here |
|---------|-----------|
| Wrong data returned from API | EF Core query log → SQL in SSMS → Check includes/filters |
| N+1 slow query | Enable EF logging → Count SQL statements → Project to DTO |
| Stale data after save | Cache key equality → Invalidation handler → Redis backplane |
| Component not updating | `StateHasChanged()` call → Event subscription → async void |
| JS interop throws | `OnAfterRenderAsync(firstRender)` check → Script load order |
| Memory leak | `IDisposable` implementation → Event unsubscribe → `DotNetObjectReference.Dispose()` |
| Circuit disconnects | Long sync operation → Payload size → Server resources |
| Telerik grid empty | `TelerikRootComponent` → `InteractiveServer` mode → `args.Data` in `OnRead` |
| MediatR handler not called | Assembly registration → `IRequest<T>` generic match → Pipeline behavior order |
| Deadlock / hang | `.Result`/`.Wait()` → Concurrent `DbContext` access → `CancellationToken` propagation |
