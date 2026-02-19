---
name: efcore-patterns
description: "Entity Framework Core patterns: Fluent API configuration, query optimization (N+1 prevention), Repository/Specification, migrations, auditing interceptors, soft delete, and connection pooling."
---

# EF Core Patterns

Entity Framework Core data access patterns for scalable, production-grade .NET applications.

## When to Activate

- Designing EF Core entities and DbContext
- Optimizing queries (N+1, AsNoTracking, split queries)
- Setting up migrations and database schema
- Implementing Repository/Specification pattern
- Configuring auditing (CreatedAt/UpdatedAt) interceptors
- Implementing soft delete or connection pooling

## Entity Configuration: Fluent API

```csharp
// ✅ Use IEntityTypeConfiguration<T> instead of data annotations
public class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> builder)
    {
        builder.ToTable("orders");
        builder.HasKey(o => o.Id);

        builder.Property(o => o.CustomerName)
            .IsRequired()
            .HasMaxLength(200);

        builder.Property(o => o.TotalAmount)
            .HasPrecision(18, 2);

        builder.HasIndex(o => o.CreatedAt);
    }
}

// Register in DbContext
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
}
```

## Relationships and N+1 Prevention

```csharp
// ✅ Eager loading with Include/ThenInclude
var orders = await _dbContext.Orders
    .Include(o => o.OrderItems)
        .ThenInclude(i => i.Product)
    .Where(o => o.Status == OrderStatus.Pending)
    .ToListAsync(ct);

// ✅ AsSplitQuery() for large Include chains (avoids cartesian explosion)
var orders = await _dbContext.Orders
    .Include(o => o.OrderItems)
    .Include(o => o.Customer)
    .AsSplitQuery()
    .ToListAsync(ct);

// ✅ AsNoTracking() for read-only queries
var dtos = await _dbContext.Orders
    .AsNoTracking()
    .Select(o => new OrderDto(o.Id, o.CustomerName, o.TotalAmount))
    .ToListAsync(ct);

// ❌ Lazy loading in APIs - causes N+1
// Never use virtual navigation properties with lazy loading in web APIs
```

## Repository + Specification Pattern

```csharp
public interface IRepository<T> where T : class, IEntity
{
    Task<T?> GetByIdAsync(int id, CancellationToken ct = default);
    Task<IReadOnlyList<T>> ListAsync(ISpecification<T> spec, CancellationToken ct = default);
    Task<int> CountAsync(ISpecification<T> spec, CancellationToken ct = default);
    Task AddAsync(T entity, CancellationToken ct = default);
    Task UpdateAsync(T entity, CancellationToken ct = default);
    Task DeleteAsync(T entity, CancellationToken ct = default);
}

public interface ISpecification<T>
{
    Expression<Func<T, bool>>? Criteria { get; }
    List<Expression<Func<T, object>>> Includes { get; }
    Expression<Func<T, object>>? OrderBy { get; }
    int? Take { get; }
    int? Skip { get; }
    bool AsNoTracking { get; }
}

// Example specification
public class ActiveOrdersSpec : Specification<Order>
{
    public ActiveOrdersSpec(int customerId)
    {
        AddCriteria(o => o.CustomerId == customerId && !o.IsDeleted);
        AddInclude(o => o.OrderItems);
        ApplyOrderByDesc(o => o.CreatedAt);
        ApplyNoTracking();
    }
}
```

## Unit of Work and Transactions

```csharp
// ✅ SaveChangesAsync as Unit of Work boundary
public async Task<Order> CreateOrderWithItemsAsync(
    CreateOrderCommand command, CancellationToken ct)
{
    var order = Order.Create(command.CustomerId, command.Items);
    _dbContext.Orders.Add(order);
    await _dbContext.SaveChangesAsync(ct);  // single transaction
    return order;
}

// ✅ Explicit transactions for cross-aggregate operations
await using var transaction = await _dbContext.Database
    .BeginTransactionAsync(ct);
try
{
    // multiple operations
    await _dbContext.SaveChangesAsync(ct);
    await transaction.CommitAsync(ct);
}
catch
{
    await transaction.RollbackAsync(ct);
    throw;
}
```

## Keyset Pagination

```csharp
// ✅ Keyset pagination for large datasets (avoid OFFSET for performance)
public async Task<IReadOnlyList<Order>> GetNextPageAsync(
    int? lastId, int pageSize, CancellationToken ct)
{
    var query = _dbContext.Orders.AsNoTracking();

    if (lastId.HasValue)
        query = query.Where(o => o.Id > lastId.Value);

    return await query
        .OrderBy(o => o.Id)
        .Take(pageSize)
        .ToListAsync(ct);
}
```

## Migrations

```bash
# ✅ Use migrations for schema changes
dotnet ef migrations add AddOrderStatusIndex
dotnet ef database update

# ❌ NEVER use EnsureCreated() in production
# context.Database.EnsureCreated();  // destroys migration history

# ✅ Apply migrations on startup (with care in multi-instance)
await context.Database.MigrateAsync(ct);
```

## Auditing Interceptor

```csharp
public class AuditInterceptor : SaveChangesInterceptor
{
    public override InterceptionResult<int> SavingChanges(
        DbContextEventData eventData, InterceptionResult<int> result)
    {
        UpdateTimestamps(eventData.Context);
        return base.SavingChanges(eventData, result);
    }

    private static void UpdateTimestamps(DbContext? context)
    {
        if (context == null) return;

        var now = DateTimeOffset.UtcNow;
        foreach (var entry in context.ChangeTracker.Entries<IAuditable>())
        {
            if (entry.State == EntityState.Added)
                entry.Entity.CreatedAt = now;
            if (entry.State is EntityState.Added or EntityState.Modified)
                entry.Entity.UpdatedAt = now;
        }
    }
}

// Register
builder.Services.AddDbContext<AppDbContext>(options =>
    options.AddInterceptors(new AuditInterceptor()));
```

## Soft Delete

```csharp
public interface ISoftDelete
{
    bool IsDeleted { get; set; }
    DateTimeOffset? DeletedAt { get; set; }
}

// Global query filter in DbContext
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    foreach (var entityType in modelBuilder.Model.GetEntityTypes()
        .Where(t => typeof(ISoftDelete).IsAssignableFrom(t.ClrType)))
    {
        modelBuilder.Entity(entityType.ClrType)
            .HasQueryFilter(e => !EF.Property<bool>(e, "IsDeleted"));
    }
}

// Soft delete instead of hard delete
public async Task DeleteAsync(Order order, CancellationToken ct)
{
    order.IsDeleted = true;
    order.DeletedAt = DateTimeOffset.UtcNow;
    await _dbContext.SaveChangesAsync(ct);
}
```

## Connection Pooling

```csharp
// ✅ AddDbContextPool for high-throughput APIs
builder.Services.AddDbContextPool<AppDbContext>(options =>
    options.UseNpgsql(connectionString, npgsql =>
    {
        npgsql.EnableRetryOnFailure(maxRetryCount: 3);
        npgsql.CommandTimeout(30);
    }));

// ✅ For background services or scoped use: AddDbContextFactory
builder.Services.AddDbContextFactory<AppDbContext>(options =>
    options.UseNpgsql(connectionString));
```
