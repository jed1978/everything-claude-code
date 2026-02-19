---
name: csharp-testing
description: "C# testing with xUnit, FluentAssertions, Moq, WebApplicationFactory integration tests, Testcontainers, and Coverlet coverage. Covers unit, integration, and contract testing patterns."
---

# C# Testing

Testing patterns for .NET applications using xUnit, FluentAssertions, Moq, and Testcontainers.

## When to Use

- Writing or fixing C# tests (unit, integration, or contract)
- Setting up test projects with xUnit and FluentAssertions
- Configuring code coverage with Coverlet
- Investigating test failures
- Setting up WebApplicationFactory for HTTP integration tests
- Using Testcontainers for database tests

## Unit Tests: xUnit

```csharp
// ✅ [Fact] for single scenario tests
public class OrderServiceTests
{
    private readonly Mock<IOrderRepository> _mockRepo = new();
    private readonly Mock<ILogger<OrderService>> _mockLogger = new();
    private readonly OrderService _sut;

    public OrderServiceTests()
    {
        _sut = new OrderService(_mockRepo.Object, _mockLogger.Object);
    }

    [Fact]
    public async Task GetOrderAsync_ReturnsOrder_WhenExists()
    {
        // Arrange
        var expected = new Order { Id = 1, CustomerName = "Alice" };
        _mockRepo.Setup(r => r.GetByIdAsync(1, default)).ReturnsAsync(expected);

        // Act
        var result = await _sut.GetOrderAsync(1, CancellationToken.None);

        // Assert
        result.Should().NotBeNull();
        result!.CustomerName.Should().Be("Alice");
    }

    [Fact]
    public async Task GetOrderAsync_ThrowsNotFoundException_WhenNotFound()
    {
        _mockRepo.Setup(r => r.GetByIdAsync(99, default)).ReturnsAsync((Order?)null);

        var act = () => _sut.GetOrderAsync(99, CancellationToken.None);

        await act.Should().ThrowAsync<OrderNotFoundException>()
            .WithMessage("*99*");
    }
}
```

## Parameterized Tests: [Theory]

```csharp
// ✅ [InlineData] for simple cases
[Theory]
[InlineData(0, false)]
[InlineData(1, true)]
[InlineData(100, true)]
[InlineData(-1, false)]
public void IsValidQuantity_ReturnsExpected(int quantity, bool expected)
{
    OrderValidator.IsValidQuantity(quantity).Should().Be(expected);
}

// ✅ [MemberData] for complex objects
public static IEnumerable<object[]> InvalidOrders =>
[
    [new CreateOrderRequest { CustomerId = 0 }, "Customer ID must be positive"],
    [new CreateOrderRequest { Items = [] }, "Order must have at least one item"]
];

[Theory]
[MemberData(nameof(InvalidOrders))]
public async Task CreateOrder_ThrowsValidationException(
    CreateOrderRequest request, string expectedMessage)
{
    var act = () => _sut.CreateAsync(request, CancellationToken.None);
    await act.Should().ThrowAsync<ValidationException>()
        .WithMessage($"*{expectedMessage}*");
}
```

## FluentAssertions

```csharp
// ✅ Value assertions
result.Should().Be(42);
result.Should().NotBeNull();
result.Should().BeGreaterThan(0);

// ✅ String assertions
name.Should().StartWith("Alice").And.HaveLength(5);
message.Should().Contain("not found").And.NotBeEmpty();

// ✅ Collection assertions
items.Should().HaveCount(3);
items.Should().Contain(i => i.IsActive);
items.Should().BeInAscendingOrder(i => i.CreatedAt);
items.Should().AllSatisfy(i => i.Price.Should().BePositive());

// ✅ Exception assertions
await act.Should().ThrowAsync<NotFoundException>();
await act.Should().NotThrowAsync();

// ✅ Object graph comparison
result.Should().BeEquivalentTo(expected, options =>
    options.Excluding(o => o.CreatedAt));
```

## Mocking: Moq

```csharp
var mockRepo = new Mock<IOrderRepository>();

// Setup return values
mockRepo.Setup(r => r.GetByIdAsync(1, It.IsAny<CancellationToken>()))
        .ReturnsAsync(new Order { Id = 1 });

// Setup exceptions
mockRepo.Setup(r => r.GetByIdAsync(-1, default))
        .ThrowsAsync(new ArgumentException("Invalid ID"));

// Verify calls
mockRepo.Verify(r => r.SaveAsync(It.IsAny<Order>(), default), Times.Once);
mockRepo.VerifyNoOtherCalls();

// Capture arguments
Order? capturedOrder = null;
mockRepo.Setup(r => r.SaveAsync(It.IsAny<Order>(), default))
        .Callback<Order, CancellationToken>((o, _) => capturedOrder = o)
        .Returns(Task.CompletedTask);
```

## Test Fixtures

```csharp
// ✅ IClassFixture<T> for shared expensive setup
public class OrderServiceTests : IClassFixture<DatabaseFixture>
{
    private readonly AppDbContext _dbContext;

    public OrderServiceTests(DatabaseFixture fixture)
    {
        _dbContext = fixture.CreateContext();
    }
}

// ✅ CollectionFixture for cross-class sharing
[CollectionDefinition("Database")]
public class DatabaseCollection : ICollectionFixture<DatabaseFixture> { }

[Collection("Database")]
public class OrderRepositoryTests
{
    // Uses shared DatabaseFixture
}
```

## Integration Tests: WebApplicationFactory

```csharp
public class OrderApiTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public OrderApiTests(WebApplicationFactory<Program> factory)
    {
        _client = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureTestServices(services =>
            {
                // Replace real dependencies with fakes
                services.RemoveAll<IOrderRepository>();
                services.AddSingleton<IOrderRepository, FakeOrderRepository>();

                // Use in-memory database
                services.RemoveAll<DbContextOptions<AppDbContext>>();
                services.AddDbContext<AppDbContext>(o =>
                    o.UseInMemoryDatabase("TestDb"));
            });
        }).CreateClient();
    }

    [Fact]
    public async Task GetOrder_Returns200_WhenExists()
    {
        var response = await _client.GetAsync("/api/orders/1");

        response.StatusCode.Should().Be(HttpStatusCode.OK);
        var order = await response.Content.ReadFromJsonAsync<OrderDto>();
        order.Should().NotBeNull();
    }

    [Fact]
    public async Task CreateOrder_Returns201_WithValidRequest()
    {
        var request = new CreateOrderRequest { CustomerId = 1, /* ... */ };
        var response = await _client.PostAsJsonAsync("/api/orders", request);

        response.StatusCode.Should().Be(HttpStatusCode.Created);
        response.Headers.Location.Should().NotBeNull();
    }
}
```

## Testcontainers

```csharp
public class OrderRepositoryTests : IAsyncLifetime
{
    private readonly PostgreSqlContainer _postgres = new PostgreSqlBuilder()
        .WithDatabase("testdb")
        .WithUsername("test")
        .WithPassword("test")
        .Build();

    private AppDbContext _dbContext = null!;

    public async Task InitializeAsync()
    {
        await _postgres.StartAsync();
        _dbContext = new AppDbContext(new DbContextOptionsBuilder<AppDbContext>()
            .UseNpgsql(_postgres.GetConnectionString())
            .Options);
        await _dbContext.Database.MigrateAsync();
    }

    public async Task DisposeAsync()
    {
        await _dbContext.DisposeAsync();
        await _postgres.DisposeAsync();
    }

    [Fact]
    public async Task SaveAndRetrieve_Order_Roundtrip()
    {
        var order = new Order { CustomerName = "Alice", TotalAmount = 99.99m };
        _dbContext.Orders.Add(order);
        await _dbContext.SaveChangesAsync();

        var retrieved = await _dbContext.Orders.FindAsync(order.Id);
        retrieved!.CustomerName.Should().Be("Alice");
    }
}
```

## Coverage: Coverlet

```bash
# Run tests with coverage
dotnet test --collect:"XPlat Code Coverage" --results-directory ./coverage

# Generate report
dotnet tool install -g dotnet-reportgenerator-globaltool
reportgenerator -reports:coverage/**/coverage.cobertura.xml \
    -targetdir:coverage/report -reporttypes:Html

# CI: fail below threshold
dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=cobertura \
    /p:Threshold=80 /p:ThresholdType=line
```

## Preventing Flaky Tests

```csharp
// ❌ NEVER use Thread.Sleep or Task.Delay without timeout
await Task.Delay(1000); // flaky!

// ✅ Use CancellationToken with timeout
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));
await WaitForConditionAsync(condition, cts.Token);

// ✅ Use event-based waiting for async operations
var tcs = new TaskCompletionSource<bool>();
service.OnCompleted += () => tcs.SetResult(true);
await tcs.Task.WaitAsync(TimeSpan.FromSeconds(5));

// ✅ Retry with Polly in integration tests for eventual consistency
await Policy.Handle<AssertionException>()
    .WaitAndRetryAsync(3, i => TimeSpan.FromSeconds(i))
    .ExecuteAsync(async () =>
    {
        var result = await GetResultAsync();
        result.Should().Be(expected);
    });
```
