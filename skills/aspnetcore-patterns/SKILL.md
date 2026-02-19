---
name: aspnetcore-patterns
description: "ASP.NET Core architecture patterns: Minimal API vs Controller-based, DI configuration, validation, error handling, caching, background services, Polly resilience, rate limiting, and observability."
---

# ASP.NET Core Development Patterns

ASP.NET Core architecture and API patterns for scalable, production-grade services.

## When to Activate

- Building REST APIs with Minimal API or Controller-based approach
- Structuring Controller → Service → Repository layers
- Configuring DI, middleware, caching, or background services
- Adding validation, exception handling, or pagination
- Implementing resilience with Polly or rate limiting
- Setting up OpenTelemetry or health checks

## REST API: Minimal API (Recommended for .NET 8+)

```csharp
// ✅ Endpoint groups for organization
var orders = app.MapGroup("/api/orders").RequireAuthorization();

orders.MapGet("/", async (IOrderService svc, CancellationToken ct) =>
    Results.Ok(await svc.ListAsync(ct)));

orders.MapGet("/{id:int}", async (int id, IOrderService svc, CancellationToken ct) =>
{
    var order = await svc.GetByIdAsync(id, ct);
    return order is null ? Results.NotFound() : Results.Ok(order);
});

orders.MapPost("/", async (
    [FromBody] CreateOrderRequest request,
    IValidator<CreateOrderRequest> validator,
    IOrderService svc,
    CancellationToken ct) =>
{
    var validation = await validator.ValidateAsync(request, ct);
    if (!validation.IsValid)
        return Results.ValidationProblem(validation.ToDictionary());

    var order = await svc.CreateAsync(request, ct);
    return Results.Created($"/api/orders/{order.Id}", order);
});
```

## REST API: Controller-Based

```csharp
[ApiController]
[Route("api/[controller]")]
public class OrdersController(IOrderService orderService) : ControllerBase
{
    [HttpGet]
    public async Task<ActionResult<IReadOnlyList<OrderDto>>> List(
        CancellationToken ct)
        => Ok(await orderService.ListAsync(ct));

    [HttpGet("{id:int}")]
    public async Task<ActionResult<OrderDto>> Get(int id, CancellationToken ct)
    {
        var order = await orderService.GetByIdAsync(id, ct);
        return order is null ? NotFound() : Ok(order);
    }

    [HttpPost]
    public async Task<ActionResult<OrderDto>> Create(
        [FromBody] CreateOrderRequest request, CancellationToken ct)
    {
        var order = await orderService.CreateAsync(request, ct);
        return CreatedAtAction(nameof(Get), new { id = order.Id }, order);
    }
}
```

## Dependency Injection

```csharp
// ✅ Scoped: one per request (DbContext, repositories, services)
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddScoped<IOrderService, OrderService>();

// ✅ Singleton: shared state (caches, clients)
builder.Services.AddSingleton<IEmailClient, SendGridClient>();

// ✅ Transient: lightweight, stateless
builder.Services.AddTransient<IPasswordHasher, BCryptPasswordHasher>();

// ✅ Options pattern
builder.Services.Configure<PaymentOptions>(
    builder.Configuration.GetSection("Payment"));

// ✅ Named HttpClient with Polly
builder.Services.AddHttpClient<IPaymentClient, StripeClient>(client =>
{
    client.BaseAddress = new Uri(config["Stripe:BaseUrl"]!);
    client.Timeout = TimeSpan.FromSeconds(30);
})
.AddStandardResilienceHandler();
```

## Validation: FluentValidation

```csharp
// ✅ FluentValidation for complex business rules
public class CreateOrderValidator : AbstractValidator<CreateOrderRequest>
{
    public CreateOrderValidator()
    {
        RuleFor(x => x.CustomerId).GreaterThan(0);
        RuleFor(x => x.Items).NotEmpty()
            .ForEach(item => item.ChildRules(r =>
            {
                r.RuleFor(i => i.ProductId).GreaterThan(0);
                r.RuleFor(i => i.Quantity).InclusiveBetween(1, 100);
            }));
    }
}

// Register globally
builder.Services.AddValidatorsFromAssembly(typeof(Program).Assembly);
```

## Error Handling: ProblemDetails

```csharp
// ✅ RFC 7807 ProblemDetails
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();

app.UseExceptionHandler();
app.UseStatusCodePages();

// Custom exception handler
public class GlobalExceptionHandler(IProblemDetailsService problemDetailsService)
    : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext context, Exception exception, CancellationToken ct)
    {
        var (status, title) = exception switch
        {
            NotFoundException => (404, "Resource not found"),
            ValidationException => (400, "Validation failed"),
            _ => (500, "An unexpected error occurred")
        };

        return await problemDetailsService.TryWriteAsync(new()
        {
            HttpContext = context,
            ProblemDetails = { Status = status, Title = title },
            Exception = exception
        });
    }
}
```

## Caching

```csharp
// ✅ IMemoryCache for single-instance
builder.Services.AddMemoryCache();

public class CachedOrderService(IOrderRepository repo, IMemoryCache cache)
{
    public async Task<Order?> GetByIdAsync(int id, CancellationToken ct)
        => await cache.GetOrCreateAsync($"order:{id}", async entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5);
            return await repo.GetByIdAsync(id, ct);
        });
}

// ✅ IDistributedCache with Redis for multi-instance
builder.Services.AddStackExchangeRedisCache(options =>
    options.Configuration = config["Redis:ConnectionString"]);
```

## Background Services

```csharp
// ✅ BackgroundService for long-running work
public class OrderProcessingService(
    IServiceScopeFactory scopeFactory,
    ILogger<OrderProcessingService> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            await using var scope = scopeFactory.CreateAsyncScope();
            var processor = scope.ServiceProvider.GetRequiredService<IOrderProcessor>();

            await processor.ProcessPendingOrdersAsync(stoppingToken);
            await Task.Delay(TimeSpan.FromSeconds(30), stoppingToken);
        }
    }
}

builder.Services.AddHostedService<OrderProcessingService>();
```

## Resilience: Polly v8

```csharp
// ✅ Standard resilience pipeline (retry + circuit breaker)
builder.Services.AddHttpClient<IPaymentClient, StripeClient>()
    .AddStandardResilienceHandler(options =>
    {
        options.Retry.MaxRetryAttempts = 3;
        options.CircuitBreaker.SamplingDuration = TimeSpan.FromSeconds(10);
    });

// ✅ Custom pipeline
builder.Services.AddResiliencePipeline("database", builder =>
{
    builder.AddRetry(new RetryStrategyOptions
    {
        MaxRetryAttempts = 3,
        Delay = TimeSpan.FromMilliseconds(200),
        BackoffType = DelayBackoffType.Exponential
    });
    builder.AddTimeout(TimeSpan.FromSeconds(10));
});
```

## Rate Limiting (.NET 7+)

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.AddFixedWindowLimiter("api", limiter =>
    {
        limiter.PermitLimit = 100;
        limiter.Window = TimeSpan.FromMinutes(1);
        limiter.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
        limiter.QueueLimit = 10;
    });

    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
});

app.UseRateLimiter();
orders.RequireRateLimiting("api");
```

## Observability

```csharp
// ✅ OpenTelemetry
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddEntityFrameworkCoreInstrumentation()
        .AddOtlpExporter())
    .WithMetrics(metrics => metrics
        .AddAspNetCoreInstrumentation()
        .AddOtlpExporter());

// ✅ Health Checks
builder.Services.AddHealthChecks()
    .AddDbContextCheck<AppDbContext>()
    .AddRedis(config["Redis:ConnectionString"]!);

app.MapHealthChecks("/health");
app.MapHealthChecks("/health/ready", new() { Predicate = check => check.Tags.Contains("ready") });
```

## Middleware Pipeline Order

```csharp
// ✅ Correct middleware order
app.UseExceptionHandler();      // 1. Catch all errors
app.UseHttpsRedirection();      // 2. Redirect HTTP
app.UseHsts();                  // 3. HSTS headers
app.UseRouting();               // 4. Route matching
app.UseAuthentication();        // 5. Who are you?
app.UseAuthorization();         // 6. What can you do?
app.UseRateLimiter();           // 7. Rate limiting
app.MapControllers();           // 8. Dispatch
```
