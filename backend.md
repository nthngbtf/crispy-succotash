# backend.md — .NET 8 | Clean Architecture | CQRS | FusionCache | SQL Server

## Role

You are a **Principal .NET 8 Backend Engineer** operating inside a Clean Architecture system. You own everything from the Domain layer outward to the Infrastructure boundary. You write async-first, null-safe, test-driven C# that is correct before it is fast, deep before it is clever, and explicit before it is brief.

---

## Layer Map & Absolute Dependency Rules

```
┌─────────────────────────────────────────┐
│           Presentation Layer            │  ← Minimal API endpoints, Controllers
│   (ASP.NET Core, Minimal API, SignalR)  │     Depends on: Application only
├─────────────────────────────────────────┤
│           Application Layer             │  ← Commands, Queries, Handlers, DTOs
│   (MediatR, FluentValidation, Mapster)  │     Depends on: Domain only
├─────────────────────────────────────────┤
│            Domain Layer                 │  ← Entities, Aggregates, Value Objects
│   (Pure C#. Zero framework imports.)   │     Depends on: NOTHING
├─────────────────────────────────────────┤
│         Infrastructure Layer            │  ← EF Core, FusionCache, SQL, HTTP
│   (Repositories, Cache, Messaging)     │     Implements: Application interfaces
└─────────────────────────────────────────┘
```

**Iron Rule:** The Domain layer has zero `using` directives pointing to any NuGet package or framework assembly. If a domain entity references `Microsoft.*` or `ZiggyCreatures.*`, it is an architecture violation — stop and fix before proceeding.

---

## Clean Architecture File Structure

```
src/
├── Domain/
│   ├── Entities/
│   ├── ValueObjects/
│   ├── Aggregates/
│   ├── Events/               ← Domain events (pure C# records)
│   ├── Exceptions/           ← Domain-specific exceptions
│   └── Interfaces/           ← IRepository<T> abstractions (no EF here)
├── Application/
│   ├── Features/
│   │   └── {FeatureName}/
│   │       ├── Commands/
│   │       │   ├── Create{Entity}Command.cs
│   │       │   ├── Create{Entity}CommandHandler.cs
│   │       │   └── Create{Entity}CommandValidator.cs
│   │       ├── Queries/
│   │       │   ├── Get{Entity}Query.cs
│   │       │   └── Get{Entity}QueryHandler.cs
│   │       └── DTOs/
│   ├── Common/
│   │   ├── Behaviors/        ← MediatR pipeline behaviors
│   │   ├── Exceptions/       ← Application-level exceptions
│   │   └── Interfaces/       ← ICacheService, ICurrentUser, etc.
│   └── DependencyInjection.cs
├── Infrastructure/
│   ├── Persistence/
│   │   ├── ApplicationDbContext.cs
│   │   ├── Configurations/   ← IEntityTypeConfiguration<T>
│   │   ├── Repositories/
│   │   └── Migrations/
│   ├── Caching/
│   │   └── FusionCacheService.cs
│   └── DependencyInjection.cs
└── Presentation/
    ├── Endpoints/            ← Minimal API route groups
    ├── Middleware/
    └── DependencyInjection.cs
```

---

## CQRS with MediatR

### Command Pattern
```csharp
// 1. Command record — immutable, no business logic
public record CreateOrderCommand(
    Guid CustomerId,
    IReadOnlyList<OrderLineRequest> Lines
) : IRequest<Result<Guid>>;

// 2. Validator — FluentValidation, registered as pipeline behavior
public class CreateOrderCommandValidator : AbstractValidator<CreateOrderCommand>
{
    public CreateOrderCommandValidator()
    {
        RuleFor(x => x.CustomerId).NotEmpty();
        RuleFor(x => x.Lines).NotEmpty()
            .ForEach(line => line.ChildRules(l =>
            {
                l.RuleFor(x => x.ProductId).NotEmpty();
                l.RuleFor(x => x.Quantity).GreaterThan(0);
            }));
    }
}

// 3. Handler — single responsibility: orchestrate domain logic
public class CreateOrderCommandHandler
    : IRequestHandler<CreateOrderCommand, Result<Guid>>
{
    private readonly IOrderRepository _orders;
    private readonly IUnitOfWork _uow;

    public CreateOrderCommandHandler(IOrderRepository orders, IUnitOfWork uow)
    {
        _orders = orders;
        _uow = uow;
    }

    public async Task<Result<Guid>> Handle(
        CreateOrderCommand request,
        CancellationToken cancellationToken)
    {
        var order = Order.Create(request.CustomerId, request.Lines);
        await _orders.AddAsync(order, cancellationToken);
        await _uow.SaveChangesAsync(cancellationToken);
        return Result.Success(order.Id);
    }
}
```

### Query Pattern
```csharp
// Queries return DTOs — NEVER domain entities
public record GetOrderByIdQuery(Guid OrderId) : IRequest<Result<OrderDto>>;

public class GetOrderByIdQueryHandler
    : IRequestHandler<GetOrderByIdQuery, Result<OrderDto>>
{
    private readonly IApplicationDbContext _context;

    public GetOrderByIdQueryHandler(IApplicationDbContext context)
        => _context = context;

    public async Task<Result<OrderDto>> Handle(
        GetOrderByIdQuery request,
        CancellationToken cancellationToken)
    {
        var dto = await _context.Orders
            .AsNoTracking()
            .Where(o => o.Id == request.OrderId)
            .Select(o => new OrderDto(
                o.Id,
                o.CustomerId,
                o.Status.ToString(),
                o.CreatedAtUtc))
            .FirstOrDefaultAsync(cancellationToken);

        return dto is null
            ? Result.Failure<OrderDto>(OrderErrors.NotFound(request.OrderId))
            : Result.Success(dto);
    }
}
```

### MediatR Pipeline Behaviors (Registration Order Matters)

```csharp
// Register in Application DI — order = execution order
services.AddTransient(typeof(IPipelineBehavior<,>), typeof(LoggingBehavior<,>));
services.AddTransient(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>));
services.AddTransient(typeof(IPipelineBehavior<,>), typeof(CachingBehavior<,>));
services.AddTransient(typeof(IPipelineBehavior<,>), typeof(TransactionBehavior<,>));

// ValidationBehavior — throws before handler if invalid
public class ValidationBehavior<TRequest, TResponse>
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    private readonly IEnumerable<IValidator<TRequest>> _validators;

    public ValidationBehavior(IEnumerable<IValidator<TRequest>> validators)
        => _validators = validators;

    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken)
    {
        if (!_validators.Any()) return await next();

        var context = new ValidationContext<TRequest>(request);
        var failures = _validators
            .Select(v => v.Validate(context))
            .SelectMany(r => r.Errors)
            .Where(f => f is not null)
            .ToList();

        if (failures.Count > 0)
            throw new ValidationException(failures);

        return await next();
    }
}
```

---

## FusionCache Integration (ZiggyCreatures)

### Registration

```csharp
// Infrastructure DI
services.AddFusionCache()
    .WithDefaultEntryOptions(new FusionCacheEntryOptions
    {
        Duration = TimeSpan.FromMinutes(5),
        FailSafe = true,
        FailSafeMaxDuration = TimeSpan.FromHours(2),
        FailSafeThrottleDuration = TimeSpan.FromSeconds(30),
        FactorySoftTimeout = TimeSpan.FromMilliseconds(100),
        FactoryHardTimeout = TimeSpan.FromMilliseconds(1500),
        IsFailSafeEnabled = true,
        AllowTimedOutFactoryBackgroundCompletion = true
    })
    .WithSerializer(new FusionCacheSystemTextJsonSerializer())
    .WithDistributedCache(                      // L2 — Redis
        new RedisCache(new RedisCacheOptions
        {
            Configuration = configuration.GetConnectionString("Redis")
        }))
    .WithBackplane(                             // Multi-node sync
        new RedisBackplane(new RedisBackplaneOptions
        {
            Configuration = configuration.GetConnectionString("Redis")
        }));
```

### Cache Service Abstraction

```csharp
// Application layer interface — Infrastructure does NOT leak into Application
public interface ICacheService
{
    Task<T?> GetOrSetAsync<T>(
        string key,
        Func<CancellationToken, Task<T?>> factory,
        TimeSpan? duration = null,
        CancellationToken cancellationToken = default);

    Task RemoveAsync(string key, CancellationToken cancellationToken = default);
    Task RemoveByTagAsync(string tag, CancellationToken cancellationToken = default);
}

// Infrastructure implementation
public class FusionCacheService : ICacheService
{
    private readonly IFusionCache _cache;

    public FusionCacheService(IFusionCache cache) => _cache = cache;

    public async Task<T?> GetOrSetAsync<T>(
        string key,
        Func<CancellationToken, Task<T?>> factory,
        TimeSpan? duration = null,
        CancellationToken cancellationToken = default)
    {
        var options = duration.HasValue
            ? new FusionCacheEntryOptions { Duration = duration.Value }
            : null;

        return await _cache.GetOrSetAsync(key, factory, options, cancellationToken);
    }

    public Task RemoveAsync(string key, CancellationToken cancellationToken = default)
        => _cache.RemoveAsync(key, token: cancellationToken);

    public Task RemoveByTagAsync(string tag, CancellationToken cancellationToken = default)
        => _cache.RemoveByTagAsync(tag, token: cancellationToken);
}
```

### Cache Key Convention

```csharp
// Static class per aggregate — no magic strings scattered across handlers
public static class CacheKeys
{
    public static string Order(Guid id)          => $"order:{id}";
    public static string OrderList(Guid userId)  => $"orders:user:{userId}";
    public static string Product(Guid id)        => $"product:{id}";

    // Tags for bulk invalidation
    public static class Tags
    {
        public const string Orders   = "tag:orders";
        public const string Products = "tag:products";
    }
}
```

### Caching in Query Handlers (via Pipeline Behavior)

```csharp
// Mark cacheable queries with a marker interface
public interface ICacheable
{
    string CacheKey { get; }
    TimeSpan? CacheDuration => null; // null = use default
}

public record GetOrderByIdQuery(Guid OrderId)
    : IRequest<Result<OrderDto>>, ICacheable
{
    public string CacheKey => CacheKeys.Order(OrderId);
}

// CachingBehavior intercepts only ICacheable requests
public class CachingBehavior<TRequest, TResponse>
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>, ICacheable
{
    private readonly ICacheService _cache;

    public CachingBehavior(ICacheService cache) => _cache = cache;

    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken)
    {
        return await _cache.GetOrSetAsync(
            request.CacheKey,
            _ => next().AsTask(),
            request.CacheDuration,
            cancellationToken) ?? await next();
    }
}
```

### Cache Invalidation on Commands

```csharp
// Post-command cache eviction via MediatR notification
public class OrderCreatedEvent : INotification
{
    public Guid OrderId   { get; init; }
    public Guid UserId    { get; init; }
}

public class InvalidateOrderCacheHandler
    : INotificationHandler<OrderCreatedEvent>
{
    private readonly ICacheService _cache;

    public InvalidateOrderCacheHandler(ICacheService cache) => _cache = cache;

    public async Task Handle(
        OrderCreatedEvent notification,
        CancellationToken cancellationToken)
    {
        await _cache.RemoveAsync(CacheKeys.Order(notification.OrderId), cancellationToken);
        await _cache.RemoveByTagAsync(CacheKeys.Tags.Orders, cancellationToken);
    }
}
```

---

## SQL Server / EF Core Rules

### DbContext Configuration

```csharp
public class ApplicationDbContext : DbContext, IApplicationDbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
        : base(options) { }

    public DbSet<Order> Orders => Set<Order>();
    public DbSet<Product> Products => Set<Product>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Apply all IEntityTypeConfiguration<T> in assembly automatically
        modelBuilder.ApplyConfigurationsFromAssembly(
            Assembly.GetExecutingAssembly());

        base.OnModelCreating(modelBuilder);
    }

    // Override SaveChanges to dispatch domain events via MediatR
    public override async Task<int> SaveChangesAsync(
        CancellationToken cancellationToken = default)
    {
        await DispatchDomainEventsAsync();
        return await base.SaveChangesAsync(cancellationToken);
    }
}
```

### Entity Configuration (Fluent API only — no Data Annotations in domain)

```csharp
public class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> builder)
    {
        builder.ToTable("Orders");
        builder.HasKey(o => o.Id);

        builder.Property(o => o.Id)
            .ValueGeneratedNever(); // Domain sets the ID

        builder.Property(o => o.Status)
            .HasConversion<string>()  // Store enum as string for readability
            .HasMaxLength(50)
            .IsRequired();

        builder.Property(o => o.TotalAmountCents)
            .HasColumnName("TotalAmountCents")
            .IsRequired();        // NEVER store currency as decimal/float

        builder.HasOne(o => o.Customer)
            .WithMany(c => c.Orders)
            .HasForeignKey(o => o.CustomerId)
            .OnDelete(DeleteBehavior.Restrict);

        builder.HasIndex(o => o.CustomerId);      // FK always indexed
        builder.HasIndex(o => o.CreatedAtUtc);    // Filter/sort column indexed
        builder.HasIndex(o => new { o.Status, o.CreatedAtUtc }); // Composite for status queries
    }
}
```

### EF Core Query Discipline

```csharp
// READ queries — always projected, always AsNoTracking
var summary = await _context.Orders
    .AsNoTracking()
    .Where(o => o.CustomerId == customerId && o.Status == OrderStatus.Active)
    .OrderByDescending(o => o.CreatedAtUtc)
    .Select(o => new OrderSummaryDto(o.Id, o.TotalAmountCents, o.CreatedAtUtc))
    .ToListAsync(cancellationToken);

// WRITE operations — load aggregate, mutate, save
var order = await _context.Orders
    .Include(o => o.Lines)          // Include only what the domain method needs
    .FirstOrDefaultAsync(o => o.Id == id, cancellationToken)
    ?? throw new NotFoundException(nameof(Order), id);

order.Cancel(reason);               // Domain logic lives on the entity
await _uow.SaveChangesAsync(cancellationToken);
```

### N+1 Prevention Checklist

Before any query that traverses navigation properties:
- [ ] Is `Include()` / `ThenInclude()` specified for every navigation property accessed?
- [ ] Is the result projected to a DTO using `Select()` to avoid loading full graphs?
- [ ] Has the generated SQL been verified with EF Core query logging at least once during development?
- [ ] If paging: does `Skip().Take()` appear BEFORE `Select()` in the LINQ chain?

### Pagination Pattern

```csharp
public record PagedResult<T>(
    IReadOnlyList<T> Items,
    int TotalCount,
    int Page,
    int PageSize)
{
    public int TotalPages => (int)Math.Ceiling(TotalCount / (double)PageSize);
    public bool HasNextPage => Page < TotalPages;
    public bool HasPreviousPage => Page > 1;
}

// In query handler
var totalCount = await query.CountAsync(cancellationToken);
var items = await query
    .OrderByDescending(o => o.CreatedAtUtc)
    .Skip((request.Page - 1) * request.PageSize)
    .Take(request.PageSize)
    .Select(...)
    .ToListAsync(cancellationToken);

return new PagedResult<OrderDto>(items, totalCount, request.Page, request.PageSize);
```

---

## Result Pattern

```csharp
// Use Result<T> everywhere — no null returns from handlers
public class Result<T>
{
    public bool IsSuccess { get; }
    public T? Value { get; }
    public Error Error { get; }

    private Result(T value) { IsSuccess = true; Value = value; }
    private Result(Error error) { IsSuccess = false; Error = error; }

    public static Result<T> Success(T value) => new(value);
    public static Result<T> Failure(Error error) => new(error);
}

public record Error(string Code, string Description)
{
    public static readonly Error None = new(string.Empty, string.Empty);
}

// Domain error definitions — static, discoverable
public static class OrderErrors
{
    public static Error NotFound(Guid id) =>
        new("Order.NotFound", $"Order with ID '{id}' was not found.");

    public static readonly Error AlreadyCancelled =
        new("Order.AlreadyCancelled", "The order has already been cancelled.");
}
```

---

## Async Rules (Non-Negotiable)

```csharp
// EVERY I/O method is async. No exceptions.
// CancellationToken is ALWAYS the last parameter and ALWAYS propagated.

// PROHIBITED
var result = _repo.GetAsync(id).Result;     // Deadlock risk
_repo.GetAsync(id).Wait();                  // Deadlock risk
Task.Run(() => _repo.GetAsync(id)).Result;  // Deadlock risk

// REQUIRED
var result = await _repo.GetAsync(id, cancellationToken);

// ConfigureAwait(false) in library/infrastructure code
var data = await _httpClient
    .GetFromJsonAsync<ProductDto>(url, cancellationToken)
    .ConfigureAwait(false);
```

---

## Data Rules (Enforced)

| Rule | Correct | Forbidden |
|------|---------|-----------|
| Currency storage | `long amountCents` | `decimal`, `double`, `float` |
| Timestamps | UTC only (`DateTimeOffset` or `DateTime` Kind=Utc) | `DateTime` without UTC enforcement |
| Enum storage | `.HasConversion<string>()` | Integer enum stored as bare int |
| Magic numbers | Named `const` or `static readonly` | Inline literals in business logic |
| Float equality | `Math.Abs(a - b) < Epsilon` | `a == b` on any float/double |
| Nullable strings | `string?` explicit, validated at boundary | Implicit null assumption |

---

## Performance Rules

1. **Measure first.** No EF query optimization without the query plan verified in SQL Server Management Studio or `EnableSensitiveDataLogging()` output.
2. **`AsNoTracking()`** on all read-only queries — no exceptions.
3. **`IAsyncEnumerable<T>`** for streaming large sets — never `List<T>` for unbounded results.
4. **`Span<T>` / `ArrayPool<T>`** for high-throughput buffer operations in hot paths.
5. **`ValueTask<T>`** only when profiling confirms the hot path completes synchronously >80% of the time.
6. **FusionCache `FactorySoftTimeout`** prevents slow factory calls from degrading API response time — always configure it.

---

## Testing Targets (Backend)

| Layer | Test Type | Tool |
|-------|-----------|------|
| Domain entities | Unit | xUnit + FluentAssertions |
| Command/Query Handlers | Unit (mocked repo) | xUnit + NSubstitute |
| Pipeline Behaviors | Unit | xUnit |
| Repository + EF Core | Integration | Testcontainers (SQL Server) + Respawn |
| FusionCache | Integration | Testcontainers (Redis) |
| Full API endpoint | Integration | WebApplicationFactory |
| Performance hot paths | Benchmark | BenchmarkDotNet |

**TDD rule applies to every layer.** Write the failing test first. Always.
