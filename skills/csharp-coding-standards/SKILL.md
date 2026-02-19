---
name: csharp-coding-standards
description: "C# coding standards for .NET services: naming conventions, records, async/await, LINQ, nullable reference types, exception handling, and project layout."
---

# C# Coding Standards

Standards for readable, maintainable C# (.NET 8+) code in ASP.NET Core services.

## When to Activate

- Writing or reviewing C# code in .NET projects
- Enforcing naming, immutability, or exception handling conventions
- Working with records, async/await patterns, or LINQ
- Reviewing Nullable Reference Types usage
- Structuring packages and project layout

## Core Principles

- Prefer clarity over cleverness
- Immutable by default; minimize shared mutable state
- async all the way up; never block
- Fail fast with meaningful exceptions via ProblemDetails
- Consistent naming and project structure

## Naming

```csharp
// ✅ Classes, interfaces, methods, properties: PascalCase
public class OrderService {}
public interface IOrderService {}
public void ProcessOrder() {}
public string CustomerName { get; init; }

// ✅ Private fields: _camelCase prefix
private readonly IOrderRepository _orderRepository;
private readonly ILogger<OrderService> _logger;

// ✅ Interfaces: I prefix
public interface IOrderRepository {}

// ✅ Async suffix for async methods
public async Task<Order> GetOrderAsync(int id, CancellationToken ct) {}

// ✅ Constants: PascalCase (not UPPER_SNAKE)
public const int MaxPageSize = 100;
private const string DefaultCurrency = "USD";
```

## Records and Immutability

```csharp
// ✅ Use records for DTOs and value objects
public record OrderDto(int Id, string CustomerName, decimal Total);
public record Money(decimal Amount, string Currency);

// ✅ with-expression for non-destructive updates
var shipped = order with { Status = OrderStatus.Shipped };

// ✅ init-only properties for mutable classes
public class Order
{
    public int Id { get; init; }
    public string CustomerName { get; init; } = string.Empty;
    public OrderStatus Status { get; set; }  // mutable only when needed
}
```

## Async/Await Patterns

```csharp
// ✅ Async all the way up
public async Task<Order> GetOrderAsync(int id, CancellationToken ct)
    => await _repository.GetByIdAsync(id, ct);

// ✅ ConfigureAwait(false) in library/infrastructure code
var data = await _dbContext.Orders.ToListAsync(ct).ConfigureAwait(false);

// ✅ CancellationToken in all public async methods
public async Task<IReadOnlyList<Order>> ListAsync(
    int page, int size, CancellationToken ct = default)

// ❌ Never block async code
var result = GetAsync().Result;   // deadlock risk
GetAsync().Wait();                // deadlock risk

// ❌ No async void (except event handlers)
public async void Handler() {}  // swallows exceptions
```

## LINQ Best Practices

```csharp
// ✅ Use LINQ for transformations
var names = orders
    .Where(o => o.IsActive)
    .Select(o => o.CustomerName)
    .ToList();

// ✅ Avoid multiple enumeration - materialize once
var list = query.ToList();  // execute once
var count = list.Count;     // use materialized

// ❌ Avoid complex nested LINQ; prefer loops for clarity
// ✅ Use async LINQ with EF Core
var items = await _dbContext.Orders
    .Where(o => o.Status == OrderStatus.Pending)
    .ToListAsync(ct);
```

## Nullable Reference Types

```csharp
// ✅ Enable project-wide in .csproj
// <Nullable>enable</Nullable>

// ✅ Explicit nullable for optional returns
public Order? FindByEmail(string email) {}

// ✅ Null-coalescing and null-conditional
var name = customer?.Name ?? "Anonymous";
var first = items?.FirstOrDefault();

// ❌ Avoid null forgiving operator without justification
var x = obj!.Property;  // only when you know it's not null
```

## Exception Handling

```csharp
// ✅ Domain-specific exceptions
public class OrderNotFoundException : Exception
{
    public OrderNotFoundException(int id)
        : base($"Order {id} was not found.") { }
}

// ✅ ProblemDetails for API errors (RFC 7807)
// Configure in Program.cs:
builder.Services.AddProblemDetails();
app.UseExceptionHandler();

// ✅ Exception filters for domain exceptions
public class DomainExceptionFilter : IExceptionFilter
{
    public void OnException(ExceptionContext context)
    {
        if (context.Exception is OrderNotFoundException ex)
        {
            context.Result = new NotFoundObjectResult(
                new ProblemDetails { Title = ex.Message });
        }
    }
}

// ✅ ExceptionDispatchInfo to preserve stack trace
ExceptionDispatchInfo.Capture(ex).Throw();

// ❌ Never swallow exceptions
try { ... } catch (Exception) { }  // WRONG
```

## Project Structure

```
src/
  MyApp.Api/          # Controllers, Minimal API endpoints, middleware
    Program.cs
    Controllers/
    Endpoints/
  MyApp.Core/         # Domain logic, interfaces, entities
    Entities/
    Interfaces/
    Services/
  MyApp.Infrastructure/ # EF Core, external services, repositories
    Data/
    Repositories/
    Services/
tests/
  MyApp.UnitTests/
  MyApp.IntegrationTests/
```

## Formatting

- `dotnet format` with `.editorconfig` for consistent style
- `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` in CI
- Microsoft.CodeAnalysis.NetAnalyzers for static analysis
- Editorconfig: `indent_style = space`, `indent_size = 4`

## Code Smells to Avoid

- Long parameter lists → use command/request records
- Deep nesting → early returns, guard clauses
- Magic strings/numbers → named constants
- Static mutable state → dependency injection
- Silent catch blocks → log and rethrow or act
- Service Locator pattern → constructor injection

## Logging

```csharp
// ✅ ILogger<T> via constructor injection
public class OrderService(ILogger<OrderService> logger)
{
    public async Task ProcessAsync(int orderId, CancellationToken ct)
    {
        logger.LogInformation("Processing order {OrderId}", orderId);
        try
        {
            // ...
            logger.LogInformation("Order {OrderId} processed", orderId);
        }
        catch (Exception ex)
        {
            logger.LogError(ex, "Failed to process order {OrderId}", orderId);
            throw;
        }
    }
}

// ✅ Serilog for structured logging
Log.Information("Order {OrderId} processed by {UserId}", orderId, userId);
```

**Remember:** Keep code intentional, typed, and observable. Optimize for maintainability.
