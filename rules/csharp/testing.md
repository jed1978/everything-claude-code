---
paths:
  - "**/*.cs"
---
# C# Testing

> This file extends [common/testing.md](../common/testing.md) with C# specific content.

## Test Framework: xUnit

```csharp
// ✅ [Fact] for single tests
[Fact]
public async Task GetOrder_ReturnsOrder_WhenExists()
{
    // Arrange
    var order = new Order { Id = 1, CustomerName = "Alice" };
    _mockRepo.Setup(r => r.GetByIdAsync(1, It.IsAny<CancellationToken>()))
             .ReturnsAsync(order);

    // Act
    var result = await _service.GetOrderAsync(1, CancellationToken.None);

    // Assert
    result.Should().NotBeNull();
    result.CustomerName.Should().Be("Alice");
}

// ✅ [Theory] + [InlineData] for parameterized tests
[Theory]
[InlineData(1, true)]
[InlineData(-1, false)]
public void IsValidId_ReturnsExpected(int id, bool expected)
{
    OrderValidator.IsValidId(id).Should().Be(expected);
}
```

## Assertions: FluentAssertions

```csharp
result.Should().NotBeNull();
result.Status.Should().Be(OrderStatus.Pending);
collection.Should().HaveCount(3).And.Contain(item => item.IsActive);
act.Should().ThrowAsync<NotFoundException>();
```

## Mocking: Moq / NSubstitute

```csharp
// Moq
var mockRepo = new Mock<IOrderRepository>();
mockRepo.Setup(r => r.GetByIdAsync(1, default)).ReturnsAsync(order);
mockRepo.Verify(r => r.SaveAsync(It.IsAny<Order>(), default), Times.Once);

// NSubstitute (alternative)
var repo = Substitute.For<IOrderRepository>();
repo.GetByIdAsync(1, default).Returns(order);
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
                services.AddSingleton<IOrderRepository, FakeOrderRepository>();
            });
        }).CreateClient();
    }

    [Fact]
    public async Task GetOrder_Returns200()
    {
        var response = await _client.GetAsync("/api/orders/1");
        response.StatusCode.Should().Be(HttpStatusCode.OK);
    }
}
```

## Container Tests: Testcontainers-dotnet

```csharp
public class DatabaseTests : IAsyncLifetime
{
    private readonly PostgreSqlContainer _postgres = new PostgreSqlBuilder().Build();

    public async Task InitializeAsync() => await _postgres.StartAsync();
    public async Task DisposeAsync() => await _postgres.DisposeAsync();

    [Fact]
    public async Task CanInsertAndQueryOrder()
    {
        await using var context = CreateDbContext(_postgres.GetConnectionString());
        // test with real database
    }
}
```

## Coverage: Coverlet

```bash
dotnet test --collect:"XPlat Code Coverage"
# Target: 80%+ line coverage
# reportgenerator -reports:coverage.xml -targetdir:coveragereport
```
