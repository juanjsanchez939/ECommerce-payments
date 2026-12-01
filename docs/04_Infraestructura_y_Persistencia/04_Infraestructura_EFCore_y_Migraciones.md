# 04. Infraestructura: Persistencia, EF Core 10 y Migraciones

> **Capa:** Infraestructura (`ECommerce.Infrastructure` · `.NET 10`)  
> **Dependencias:** `Microsoft.EntityFrameworkCore` (10.x), `Microsoft.EntityFrameworkCore.SqlServer` (o SQLite), `ECommerce.Application`, `ECommerce.Domain`.  
> **Objetivo:** Implementar la persistencia de datos mediante Entity Framework Core 10, configuraciones Fluent API, migraciones Code-First, control de concurrencia optimista y el patrón Unit of Work.

---

## PARTE 1: DEFINICIONES ESENCIALES (Teoría para Exámenes)

### 1. ¿Qué es la Capa de Infraestructura?
* Es la capa externa encargada de los **detalles técnicos y de comunicación externa**: acceso a bases de datos relacionales, clientes HTTP externos, envío de emails o almacenamiento en la nube.
* Implementa las interfaces definidas en `Application` mediante el principio de **Inversión de Dependencias (DIP)**.

### 2. ¿Qué es un ORM y qué problemas resuelve?
* **ORM (Object-Relational Mapper):** Herramienta que mapea automáticamente tablas relacionales a clases de C#, y viceversa.
* **Problemas que resuelve:**
  * Elimina strings SQL manuales repetitivos y la gestión manual de conexiones `SqlConnection`.
  * Ofrece consultas fuertemente tipadas y seguras mediante **LINQ**.
  * Previene ataques de **Inyección SQL** mediante consultas parametrizadas automáticas.

### 3. Conceptos Clave de EF Core 10
* **`DbContext`:** Representa la sesión con la base de datos. Implementa los patrones **Unit of Work** (coordina escrituras) e **Identity Map** (garantiza una sola instancia en memoria por registro).
* **`DbSet<T>`:** Colección de entidades mapeadas a una tabla consultable.
* **Fluent API vs Data Annotations:** En Clean Architecture se prefiere **Fluent API** porque permite configurar claves, tipos de columnas y relaciones en clases separadas sin contaminar las entidades del Dominio con atributos externos como `[Table]` o `[Column]`.
* **Concurrencia Optimista:** Permite lecturas simultáneas y detecta colisiones al guardar usando un token de versión (`RowVersion`). Si dos usuarios compran la última unidad al mismo tiempo, el segundo recibe una `DbUpdateConcurrencyException`, evitando sobreventas sin bloquear la base de datos.

---

## PARTE 2: MAPA DE ARCHIVOS A CREAR EN EL PROYECTO

Dentro del proyecto `src/ECommerce.Infrastructure/`, vas a crear las siguientes carpetas y archivos:

```text
src/
└── ECommerce.Infrastructure/
    ├── DependencyInjection.cs                 👈 Archivo 1: Registro de DbContext y Repositorios
    └── Persistence/
        ├── ApplicationDbContext.cs            👈 Archivo 2: DbContext de EF Core 10
        ├── UnitOfWork.cs                      👈 Archivo 3: Coordinador transaccional
        ├── Configurations/
        │   ├── ProductConfiguration.cs        👈 Archivo 4: Fluent API Producto
        │   ├── CartConfiguration.cs           👈 Archivo 5: Fluent API Carrito
        │   └── OrderConfiguration.cs          👈 Archivo 6: Fluent API Orden
        └── Repositories/
            ├── ProductRepository.cs           👈 Archivo 7: Repositorio con LINQ paginado
            ├── CartRepository.cs              👈 Archivo 8: Repositorio de carrito
            └── OrderRepository.cs             👈 Archivo 9: Repositorio de órdenes
```

---

## PARTE 3: COMANDOS CLI EN BASH (.NET 10)

```bash
# 1. Instalar o actualizar la herramienta global dotnet-ef para .NET 10 (fijando versión 10.x)
dotnet tool install --global dotnet-ef --version 10.0.15
# Si ya la tenías instalada: dotnet tool update --global dotnet-ef --version 10.0.15

# Nota en Linux: si tu terminal dice que 'dotnet ef' no se encuentra, agregá las herramientas globales al PATH:
# export PATH="$PATH:$HOME/.dotnet/tools"

# 2. Instalar paquetes de EF Core 10 en Infrastructure (con --version 10.0.15 para evitar que NuGet baje EF Core 11)
dotnet add src/ECommerce.Infrastructure package Microsoft.EntityFrameworkCore --version 10.0.15
dotnet add src/ECommerce.Infrastructure package Microsoft.EntityFrameworkCore.Sqlite --version 10.0.15      # Recomendado en Linux (cero configuración)
# O si usás SQL Server en Docker:
# dotnet add src/ECommerce.Infrastructure package Microsoft.EntityFrameworkCore.SqlServer --version 10.0.15
dotnet add src/ECommerce.Infrastructure package Microsoft.EntityFrameworkCore.Tools --version 10.0.15
dotnet add src/ECommerce.Infrastructure package Microsoft.Extensions.Configuration.Abstractions --version 10.0.15

# 3. Instalar Design en el proyecto de inicio (WebApi) — obligatorio para que funcione 'dotnet ef'
dotnet add src/ECommerce.WebApi package Microsoft.EntityFrameworkCore.Design --version 10.0.15
```

### Configuración de Connection String (`src/ECommerce.WebApi/appsettings.json`)
Antes de crear o aplicar migraciones, agregá la sección `ConnectionStrings` en `src/ECommerce.WebApi/appsettings.json`:

* **Opción A — SQLite (nativo y directo en Linux, recomendado para desarrollo local):**
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=ecommerce.db"
  }
}
```
* **Opción B — SQL Server (en Linux se ejecuta mediante contenedor Docker, ya que `LocalDB` es exclusivo de Windows):**
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost,1433;Database=ECommerceDb;User Id=sa;Password=TuPasswordSegura123!;TrustServerCertificate=True;"
  }
}
```

### Comandos de Migraciones (Bash)
> ⚠️ **Importante:** Para que `dotnet ef` encuentre `ApplicationDbContext`, primero debés haber creado los archivos de la **Parte 4** y registrado `builder.Services.AddInfrastructureServices(builder.Configuration);` en `src/ECommerce.WebApi/Program.cs` (o ejecutar estos comandos al terminar la Unidad 06).

```bash
# 4. Crear una nueva migración (ejecutar desde la raíz de la solución)
dotnet ef migrations add InitialCreate --project src/ECommerce.Infrastructure --startup-project src/ECommerce.WebApi

# 5. Aplicar las migraciones a la base de datos
dotnet ef database update --project src/ECommerce.Infrastructure --startup-project src/ECommerce.WebApi

# 6. Revertir la última migración (si aún no fue aplicada)
dotnet ef migrations remove --project src/ECommerce.Infrastructure --startup-project src/ECommerce.WebApi
```

---

## PARTE 4: CÓDIGO C# CON RUTA EXACTA DE CADA ARCHIVO

### 1. Registro de Servicios de Infraestructura (`DependencyInjection.cs`)
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Infrastructure/DependencyInjection.cs`
* **Propósito:** Registra `ApplicationDbContext`, `UnitOfWork` y todos los repositorios como `Scoped` (una instancia por petición HTTP).

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using ECommerce.Application.Interfaces;
using ECommerce.Infrastructure.Persistence;
using ECommerce.Infrastructure.Persistence.Repositories;

namespace ECommerce.Infrastructure;

public static class DependencyInjection
{
    public static IServiceCollection AddInfrastructureServices(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        services.AddDbContext<ApplicationDbContext>(options =>
            options.UseSqlServer(configuration.GetConnectionString("DefaultConnection")));
        // Si usás SQLite local: options.UseSqlite(configuration.GetConnectionString("DefaultConnection"))

        services.AddScoped<IUnitOfWork, UnitOfWork>();
        services.AddScoped<IProductRepository, ProductRepository>();
        services.AddScoped<ICartRepository, CartRepository>();
        services.AddScoped<IOrderRepository, OrderRepository>();

        return services;
    }
}
```

---

### 2. Configuración de Producto con Concurrencia Optimista
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Infrastructure/Persistence/Configurations/ProductConfiguration.cs`
* **Propósito:** Mapea la tabla `Products`, tipos de dato decimal y marca `RowVersion` como token de concurrencia.

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;
using ECommerce.Domain.Entities;

namespace ECommerce.Infrastructure.Persistence.Configurations;

public class ProductConfiguration : IEntityTypeConfiguration<Product>
{
    public void Configure(EntityTypeBuilder<Product> builder)
    {
        builder.ToTable("Products");
        builder.HasKey(p => p.Id);

        builder.Property(p => p.Name).IsRequired().HasMaxLength(150);
        builder.Property(p => p.Description).HasMaxLength(1000);
        builder.Property(p => p.Price).HasColumnType("decimal(18,2)").IsRequired();
        builder.Property(p => p.Stock).IsRequired();

        // Control de Concurrencia Optimista para Stock (nativo en SQL Server).
        // Nota: Si usás SQLite, cambiá .IsRowVersion() por .IsConcurrencyToken()
        builder.Property(p => p.RowVersion).IsRowVersion();
    }
}
```

---

### 3. Configuración de Carrito y CartItem
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Infrastructure/Persistence/Configurations/CartConfiguration.cs`
* **Propósito:** Mapea `Carts` y la relación uno a muchos en cascada con `CartItems`.

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;
using ECommerce.Domain.Entities;

namespace ECommerce.Infrastructure.Persistence.Configurations;

public class CartConfiguration : IEntityTypeConfiguration<Cart>
{
    public void Configure(EntityTypeBuilder<Cart> builder)
    {
        builder.ToTable("Carts");
        builder.HasKey(c => c.Id);
        builder.HasIndex(c => c.UserId).IsUnique();

        builder.HasMany(c => c.Items)
            .WithOne()
            .HasForeignKey(i => i.CartId)
            .OnDelete(DeleteBehavior.Cascade);

        builder.Navigation(c => c.Items).UsePropertyAccessMode(PropertyAccessMode.Field);
    }
}

public class CartItemConfiguration : IEntityTypeConfiguration<CartItem>
{
    public void Configure(EntityTypeBuilder<CartItem> builder)
    {
        builder.ToTable("CartItems");
        builder.HasKey(ci => ci.Id);
        // El Guid se genera en el dominio: evita que EF Core confunda un ítem nuevo con uno modificado
        builder.Property(ci => ci.Id).ValueGeneratedNever();
        builder.Property(ci => ci.ProductName).IsRequired().HasMaxLength(150);
        builder.Property(ci => ci.UnitPrice).HasColumnType("decimal(18,2)");
    }
}
```

---

### 4. Configuración de Orden con Value Object Address
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Infrastructure/Persistence/Configurations/OrderConfiguration.cs`
* **Propósito:** Mapea la tabla `Orders` usando `.OwnsOne()` para persistir el Value Object `Address` dentro de la misma tabla.

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;
using ECommerce.Domain.Entities;

namespace ECommerce.Infrastructure.Persistence.Configurations;

public class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> builder)
    {
        builder.ToTable("Orders");
        builder.HasKey(o => o.Id);

        builder.Property(o => o.TotalAmount).HasColumnType("decimal(18,2)").IsRequired();
        builder.Property(o => o.Status).HasConversion<string>().HasMaxLength(30);

        // Mapea el Value Object Address a columnas en la misma tabla Orders
        builder.OwnsOne(o => o.ShippingAddress, a =>
        {
            a.Property(p => p.Street).HasColumnName("ShippingStreet").HasMaxLength(200).IsRequired();
            a.Property(p => p.City).HasColumnName("ShippingCity").HasMaxLength(100).IsRequired();
            a.Property(p => p.State).HasColumnName("ShippingState").HasMaxLength(100).IsRequired();
            a.Property(p => p.PostalCode).HasColumnName("ShippingPostalCode").HasMaxLength(20).IsRequired();
            a.Property(p => p.Country).HasColumnName("ShippingCountry").HasMaxLength(100).IsRequired();
        });

        builder.HasMany(o => o.Items)
            .WithOne()
            .HasForeignKey(i => i.OrderId)
            .OnDelete(DeleteBehavior.Cascade);

        builder.Navigation(o => o.Items).UsePropertyAccessMode(PropertyAccessMode.Field);
    }
}

public class OrderItemConfiguration : IEntityTypeConfiguration<OrderItem>
{
    public void Configure(EntityTypeBuilder<OrderItem> builder)
    {
        builder.ToTable("OrderItems");
        builder.HasKey(oi => oi.Id);
        builder.Property(oi => oi.Id).ValueGeneratedNever();
        builder.Property(oi => oi.ProductName).IsRequired().HasMaxLength(150);
        builder.Property(oi => oi.UnitPrice).HasColumnType("decimal(18,2)").IsRequired();
    }
}
```

---

### 5. ApplicationDbContext de EF Core 10
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Infrastructure/Persistence/ApplicationDbContext.cs`
* **Propósito:** El DbContext central que expone los `DbSet<T>` y aplica automáticamente todas las configuraciones Fluent API mediante `ApplyConfigurationsFromAssembly`.

```csharp
using Microsoft.EntityFrameworkCore;
using ECommerce.Domain.Entities;

namespace ECommerce.Infrastructure.Persistence;

public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) : base(options) { }

    public DbSet<Product> Products => Set<Product>();
    public DbSet<Cart> Carts => Set<Cart>();
    public DbSet<CartItem> CartItems => Set<CartItem>();
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<OrderItem> OrderItems => Set<OrderItem>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(ApplicationDbContext).Assembly);
    }
}
```

---

### 6. Implementación de `UnitOfWork` Transaccional
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Infrastructure/Persistence/UnitOfWork.cs`
* **Propósito:** Implementa la interfaz `IUnitOfWork` para ejecutar transacciones atómicas con `BeginTransactionAsync()`.

```csharp
using Microsoft.EntityFrameworkCore;
using ECommerce.Application.Interfaces;

namespace ECommerce.Infrastructure.Persistence;

public class UnitOfWork : IUnitOfWork
{
    private readonly ApplicationDbContext _context;

    public UnitOfWork(ApplicationDbContext context)
    {
        _context = context;
    }

    public async Task<int> SaveChangesAsync(CancellationToken ct = default)
    {
        return await _context.SaveChangesAsync(ct);
    }

    public async Task<T> ExecuteInTransactionAsync<T>(Func<Task<T>> action, CancellationToken ct = default)
    {
        var strategy = _context.Database.CreateExecutionStrategy();

        return await strategy.ExecuteAsync(async () =>
        {
            await using var transaction = await _context.Database.BeginTransactionAsync(ct);
            try
            {
                var result = await action();
                await _context.SaveChangesAsync(ct);
                await transaction.CommitAsync(ct);
                return result;
            }
            catch
            {
                await transaction.RollbackAsync(ct);
                throw;
            }
        });
    }
}
```

---

### 7. Repositorio de Productos con Paginación LINQ
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Infrastructure/Persistence/Repositories/ProductRepository.cs`
* **Propósito:** Consultas a la base de datos con paginación (`Skip`/`Take`), ordenamiento dinámico y filtros.

```csharp
using Microsoft.EntityFrameworkCore;
using ECommerce.Application.Common.Models;
using ECommerce.Application.Features.Products.Queries;
using ECommerce.Application.Interfaces;
using ECommerce.Domain.Entities;

namespace ECommerce.Infrastructure.Persistence.Repositories;

public class ProductRepository : IProductRepository
{
    private readonly ApplicationDbContext _context;

    public ProductRepository(ApplicationDbContext context)
    {
        _context = context;
    }

    public async Task<Product?> GetByIdAsync(Guid id, CancellationToken ct = default)
    {
        return await _context.Products.FirstOrDefaultAsync(p => p.Id == id, ct);
    }

    public async Task AddAsync(Product product, CancellationToken ct = default)
    {
        await _context.Products.AddAsync(product, ct);
    }

    public Task UpdateAsync(Product product, CancellationToken ct = default)
    {
        _context.Products.Update(product);
        return Task.CompletedTask;
    }

    public async Task<PagedResult<ProductDto>> GetPagedAsync(GetProductsPagedQuery query, CancellationToken ct = default)
    {
        var dbQuery = _context.Products.AsNoTracking().Where(p => p.IsActive);

        if (query.CategoryId.HasValue)
            dbQuery = dbQuery.Where(p => p.CategoryId == query.CategoryId.Value);

        if (!string.IsNullOrWhiteSpace(query.SearchTerm))
        {
            var term = query.SearchTerm.Trim().ToLower();
            dbQuery = dbQuery.Where(p => p.Name.ToLower().Contains(term));
        }

        if (query.MinPrice.HasValue)
            dbQuery = dbQuery.Where(p => p.Price >= query.MinPrice.Value);

        if (query.MaxPrice.HasValue)
            dbQuery = dbQuery.Where(p => p.Price <= query.MaxPrice.Value);

        dbQuery = query.SortBy switch
        {
            "price_asc" => dbQuery.OrderBy(p => p.Price),
            "price_desc" => dbQuery.OrderByDescending(p => p.Price),
            _ => dbQuery.OrderBy(p => p.Name)
        };

        var totalCount = await dbQuery.CountAsync(ct);

        var items = await dbQuery
            .Skip((query.PageNumber - 1) * query.PageSize)
            .Take(query.PageSize)
            .Select(p => new ProductDto(p.Id, p.Name, p.Description, p.Price, p.Stock, p.CategoryId))
            .ToListAsync(ct);

        return new PagedResult<ProductDto>(items, totalCount, query.PageNumber, query.PageSize);
    }
}
```

---

### 8. Repositorios de Carrito y Órdenes
* **Acción:** Crear dos archivos nuevos.
* **Ruta 1:** `src/ECommerce.Infrastructure/Persistence/Repositories/CartRepository.cs`
* **Ruta 2:** `src/ECommerce.Infrastructure/Persistence/Repositories/OrderRepository.cs`

```csharp
// Archivo: src/ECommerce.Infrastructure/Persistence/Repositories/CartRepository.cs
using Microsoft.EntityFrameworkCore;
using ECommerce.Application.Interfaces;
using ECommerce.Domain.Entities;

namespace ECommerce.Infrastructure.Persistence.Repositories;

public class CartRepository : ICartRepository
{
    private readonly ApplicationDbContext _context;

    public CartRepository(ApplicationDbContext context)
    {
        _context = context;
    }

    public async Task<Cart?> GetByUserIdAsync(Guid userId, CancellationToken ct = default)
    {
        return await _context.Carts
            .Include(c => c.Items)
            .FirstOrDefaultAsync(c => c.UserId == userId, ct);
    }

    public async Task SaveAsync(Cart cart, CancellationToken ct = default)
    {
        // Si el carrito es nuevo (aún no está siendo rastreado por EF Core), lo agregamos.
        // Si ya fue cargado con GetByUserIdAsync, el Change Tracker de EF Core detecta automáticamente los cambios en Items.
        if (_context.Entry(cart).State == EntityState.Detached)
        {
            await _context.Carts.AddAsync(cart, ct);
        }

        await _context.SaveChangesAsync(ct);
    }
}
```

```csharp
// Archivo: src/ECommerce.Infrastructure/Persistence/Repositories/OrderRepository.cs
using Microsoft.EntityFrameworkCore;
using ECommerce.Application.Interfaces;
using ECommerce.Domain.Entities;

namespace ECommerce.Infrastructure.Persistence.Repositories;

public class OrderRepository : IOrderRepository
{
    private readonly ApplicationDbContext _context;

    public OrderRepository(ApplicationDbContext context)
    {
        _context = context;
    }

    public async Task AddAsync(Order order, CancellationToken ct = default)
    {
        await _context.Orders.AddAsync(order, ct);
    }

    public async Task<Order?> GetByIdAsync(Guid id, CancellationToken ct = default)
    {
        return await _context.Orders
            .Include(o => o.Items)
            .FirstOrDefaultAsync(o => o.Id == id, ct);
    }
}
```
