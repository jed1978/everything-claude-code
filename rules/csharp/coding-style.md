---
paths:
  - "**/*.cs"
  - "**/*.csproj"
---
# C# Coding Style

> This file extends [common/coding-style.md](../common/coding-style.md) with C# specific content.

## Naming Conventions

```csharp
// ✅ Classes, methods, properties: PascalCase
public class OrderService {}
public void ProcessOrder() {}
public string CustomerName { get; init; }

// ✅ Private fields: _camelCase prefix
private readonly IOrderRepository _orderRepository;

// ✅ Interfaces: I prefix
public interface IOrderRepository {}

// ✅ Async methods: Async suffix
public async Task<Order> GetOrderAsync(int id, CancellationToken ct) {}

// ✅ Constants: PascalCase
public const int MaxPageSize = 100;
```

## Records and Immutability

```csharp
// ✅ Use records for immutable data
public record OrderDto(int Id, string CustomerName, decimal Total);

// ✅ with-expression for non-destructive updates
var updated = order with { Status = OrderStatus.Shipped };

// ✅ init-only properties
public class Order
{
    public int Id { get; init; }
    public string CustomerName { get; init; } = string.Empty;
}
```

## Nullable Reference Types

```csharp
// ✅ Enable at project level in .csproj
// <Nullable>enable</Nullable>

// ✅ Or per-file
#nullable enable

// ✅ Explicit nullable annotations
public string? FindCustomerEmail(int customerId) {}

// ❌ Never suppress without justification
var name = obj!.Name; // avoid unless necessary
```

## Modern C# Idioms

```csharp
// ✅ file-scoped namespaces (C# 10+)
namespace MyApp.Services;

// ✅ global usings in GlobalUsings.cs
global using System;
global using System.Collections.Generic;
global using Microsoft.Extensions.Logging;

// ✅ Pattern matching
if (shape is Circle { Radius: > 0 } circle)
{
    logger.LogDebug("Circle radius: {Radius}", circle.Radius);
}

// ✅ Switch expressions
string description = status switch
{
    OrderStatus.Pending => "Awaiting processing",
    OrderStatus.Shipped => "On the way",
    _ => "Unknown"
};
```

## Formatting Tools

- Use `dotnet format` with `.editorconfig` for consistent style
- Enable `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` in CI
- Roslyn Analyzers (Microsoft.CodeAnalysis.NetAnalyzers) for code quality
