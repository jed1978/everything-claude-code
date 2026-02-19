---
paths:
  - "**/*.cs"
---
# C# Patterns

> This file extends [common/patterns.md](../common/patterns.md) with C# specific content.

## Async/Await

```csharp
// ✅ Correct: async all the way up
public async Task<Order> GetOrderAsync(int id, CancellationToken ct)
{
    return await _repository.GetByIdAsync(id, ct);
}

// ❌ Never block async code
var result = GetOrderAsync(id).Result;  // deadlock risk
GetOrderAsync(id).Wait();              // deadlock risk

// ❌ Avoid async void (except event handlers)
// public async void DoSomething() {}  // swallows exceptions

// ✅ ConfigureAwait(false) in library code
var data = await _dbContext.Orders.ToListAsync(ct).ConfigureAwait(false);
```

## CancellationToken Propagation

```csharp
// ✅ Accept CancellationToken in all async public methods
public async Task<IReadOnlyList<Order>> ListOrdersAsync(
    int page, int pageSize, CancellationToken cancellationToken = default)
{
    return await _dbContext.Orders
        .Skip(page * pageSize)
        .Take(pageSize)
        .ToListAsync(cancellationToken);
}
```

## Repository + Specification Pattern

```csharp
public interface IRepository<T> where T : class
{
    Task<T?> GetByIdAsync(int id, CancellationToken ct = default);
    Task<IReadOnlyList<T>> ListAsync(ISpecification<T> spec, CancellationToken ct = default);
    Task AddAsync(T entity, CancellationToken ct = default);
}

public interface ISpecification<T>
{
    Expression<Func<T, bool>> Criteria { get; }
    List<Expression<Func<T, object>>> Includes { get; }
}
```

## Options Pattern

```csharp
// appsettings.json
// { "PaymentGateway": { "ApiKey": "...", "TimeoutSeconds": 30 } }

public class PaymentGatewayOptions
{
    public string ApiKey { get; set; } = string.Empty;
    public int TimeoutSeconds { get; set; } = 30;
}

// Registration
builder.Services.Configure<PaymentGatewayOptions>(
    builder.Configuration.GetSection("PaymentGateway"));

// Usage
public class PaymentService(IOptions<PaymentGatewayOptions> options)
{
    private readonly PaymentGatewayOptions _options = options.Value;
}
```

## Result Type / Error Handling

```csharp
// ✅ Use ProblemDetails for API errors (RFC 7807) — .NET 8+ recommended approach
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();

app.UseExceptionHandler();

// GlobalExceptionHandler implements IExceptionHandler:
// public class GlobalExceptionHandler(IProblemDetailsService pds) : IExceptionHandler
// {
//     public async ValueTask<bool> TryHandleAsync(HttpContext ctx, Exception ex, CancellationToken ct)
//     {
//         var status = ex is NotFoundException ? 404 : 500;
//         return await pds.TryWriteAsync(new() { HttpContext = ctx,
//             ProblemDetails = { Status = status }, Exception = ex });
//     }
// }

// ✅ Domain-specific result type (optional)
public record Result<T>(T? Value, string? Error, bool IsSuccess)
{
    public static Result<T> Ok(T value) => new(value, null, true);
    public static Result<T> Fail(string error) => new(default, error, false);
}
```
