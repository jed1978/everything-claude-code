---
paths:
  - "**/*.cs"
---
# C# Security

> This file extends [common/security.md](../common/security.md) with C# specific content.

## SQL Injection Prevention

```csharp
// ❌ NEVER: String concatenation in SQL
var sql = $"SELECT * FROM Orders WHERE Id = {id}";
context.Database.ExecuteSqlRaw(sql); // SQL INJECTION!

// ✅ ALWAYS: Parameterized queries
context.Orders.FromSqlRaw("SELECT * FROM Orders WHERE Id = {0}", id);
// Or better: use LINQ which is always parameterized
context.Orders.Where(o => o.Id == id).ToListAsync(ct);
```

## Async Safety

```csharp
// ❌ NEVER: Block on async in async paths - causes deadlocks
public async Task<IActionResult> Get()
{
    var result = _service.GetAsync().Result; // DEADLOCK!
    return Ok(result);
}

// ✅ ALWAYS: Await properly
public async Task<IActionResult> Get(CancellationToken ct)
{
    var result = await _service.GetAsync(ct);
    return Ok(result);
}
```

## Secrets Management

```csharp
// ❌ NEVER: Hardcoded secrets
private const string ApiKey = "sk-1234567890abcdef"; // DO NOT COMMIT!

// ❌ NEVER: Secrets in appsettings.json (committed to repo)
// { "ApiKey": "real-secret-here" }

// ✅ Development: User Secrets
// dotnet user-secrets set "ApiKey" "your-dev-key"
// Access via IConfiguration["ApiKey"]

// ✅ Production: Environment variables or Azure Key Vault
builder.Configuration.AddEnvironmentVariables();
builder.Configuration.AddAzureKeyVault(vaultUri, credential);
```

## Input Validation

```csharp
// ✅ FluentValidation for complex rules
public class CreateOrderValidator : AbstractValidator<CreateOrderRequest>
{
    public CreateOrderValidator()
    {
        RuleFor(x => x.CustomerName).NotEmpty().MaximumLength(100);
        RuleFor(x => x.Amount).GreaterThan(0).LessThanOrEqualTo(10000);
    }
}

// ✅ HtmlSanitizer for HTML content
var sanitizer = new HtmlSanitizer();
var safeHtml = sanitizer.Sanitize(userInput);
```

## NuGet Vulnerability Scanning

```bash
# Run before deployment or in CI
dotnet list package --vulnerable
dotnet list package --deprecated
```

## Security Checklist

- [ ] `#nullable enable` enabled project-wide
- [ ] No `string.Format` / interpolation in raw SQL
- [ ] No `.Result`/`.Wait()` in async code paths
- [ ] Secrets use User Secrets (dev) / Key Vault (prod)
- [ ] `dotnet list package --vulnerable` passes clean
- [ ] Input validated with FluentValidation at API boundary
- [ ] `[Authorize]` applied to all protected endpoints
