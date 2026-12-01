# 03. Capa de Aplicación: CQRS, MediatR y Casos de Uso

> **Capa:** Aplicación (`ECommerce.Application` · `.NET 10`)  
> **Dependencias:** `ECommerce.Domain`, `MediatR (12.4.1)`, `FluentValidation`.  
> **Objetivo:** Orquestar los casos de uso del E-Commerce (Catálogo paginado, Alta de productos, Carrito y Checkout atómico) utilizando el patrón CQRS y Pipeline Behaviors.

---

## PARTE 1: DEFINICIONES ESENCIALES (Teoría para Exámenes)

### 1. ¿Qué es la Capa de Aplicación?
* Es la **orquestadora del sistema**. Coordina el flujo de información: recibe peticiones, consulta repositorios, invoca métodos en las entidades de dominio y persiste los cambios.
* **Dónde viven las reglas:**
  * Las *reglas de negocio centrales* (ej: *"no permitir stock negativo"*) viven en **Dominio**.
  * Las *reglas de flujo y orquestación* (ej: *"si el usuario paga, descontar stock, crear orden y vaciar el carrito"*) viven en **Aplicación**.

### 2. Patrón CQRS (Command Query Responsibility Segregation)
Establece que **leer datos y escribir datos son operaciones conceptualmente distintas** que deben modelarse por separado:

```mermaid
flowchart TD
    Request["Petición HTTP"] --> Decision{"¿Qué tipo de operación es?"}
    Decision -->|"Lectura (Query)"| QueryHandler["Query Handler (Lectura optimizada, retorna DTO)"]
    Decision -->|"Escritura (Command)"| CommandHandler["Command Handler (Mutación, transaccional, valida negocio)"]
```

* **Command (Comando):**
  * Representa una intención de **cambiar el estado** del sistema (`CreateProductCommand`, `CheckoutOrderCommand`).
  * Retorna datos mínimos (ej. un `Guid` generado o un `Result`).
* **Query (Consulta):**
  * Representa una solicitud de **lectura de datos** (`GetProductsPagedQuery`).
  * Es **idempotente y sin efectos secundarios** (no modifica la base de datos). Retorna siempre DTOs.

### 3. Patrón Mediator y MediatR
* Desacopla los controladores de la lógica de aplicación. El controlador solo hace `_mediator.Send(command)`.
* `IRequest<TResponse>`: El mensaje a procesar.
* `IRequestHandler<TRequest, TResponse>`: El manejador que contiene la lógica.

### 4. DTOs (Data Transfer Objects)
* **¿Por qué nunca exponer Entidades de Dominio en los endpoints?**
  1. **Evitar Over-Posting:** Evita que clientes maliciosos modifiquen campos internos enviando propiedades adicionales en el JSON.
  2. **Desacoplamiento:** Permite evolucionar las tablas de base de datos sin romper el contrato público que consume el frontend.
  3. **Evitar referencias circulares:** EF Core genera navegación bidireccional (`Order` -> `OrderItem` -> `Order`) que rompe la serialización a JSON.

---

## PARTE 2: PAQUETES NUGET EN POWERSHELL (.NET 10)

Ejecutá estos comandos desde la raíz de tu solución para instalar las dependencias de la capa `Application`:

```powershell
# MediatR 12.4.1 (última versión 100% gratuita Apache 2.0, totalmente compatible con .NET 10)
dotnet add src/ECommerce.Application package MediatR --version 12.4.1

# FluentValidation + integración con Dependency Injection
dotnet add src/ECommerce.Application package FluentValidation
dotnet add src/ECommerce.Application package FluentValidation.DependencyInjectionExtensions
```

---

## PARTE 3: MAPA DE ARCHIVOS A CREAR EN EL PROYECTO

Dentro del proyecto `src/ECommerce.Application/`, vas a crear las siguientes carpetas y archivos:

```text
src/
└── ECommerce.Application/
    ├── DependencyInjection.cs                 👈 Archivo 1: Registro de MediatR y Validators
    ├── Common/
    │   ├── Models/
    │   │   └── PagedResult.cs                 👈 Archivo 2: Estructura de paginación
    │   ├── Interfaces/
    │   │   └── ITransactionalRequest.cs       👈 Archivo 3: Marcador para transacciones
    │   └── Behaviors/
    │       └── TransactionBehavior.cs         👈 Archivo 4: Pipeline de transacciones
    ├── Interfaces/
    │   ├── IProductRepository.cs              👈 Archivo 5: Contrato de productos
    │   ├── ICartRepository.cs                 👈 Archivo 6: Contrato de carrito
    │   ├── IOrderRepository.cs                👈 Archivo 7: Contrato de pedidos
    │   └── IUnitOfWork.cs                     👈 Archivo 8: Contrato de transacciones
    └── Features/
        ├── Products/
        │   ├── Queries/
        │   │   └── GetProductsPagedQuery.cs   👈 Archivo 9: Consulta de catálogo
        │   └── Commands/
        │       └── CreateProductCommand.cs    👈 Archivo 10: Crear producto (Admin)
        ├── Cart/
        │   └── Commands/
        │       └── AddItemToCartCommand.cs    👈 Archivo 11: Agregar al carrito
        └── Orders/
            └── Commands/
                └── CheckoutOrderCommand.cs    👈 Archivo 12: Finalizar compra
```

---

## PARTE 4: CÓDIGO C# CON RUTA EXACTA DE CADA ARCHIVO

### 1. Registro de Servicios de la Capa (`DependencyInjection.cs`)
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Application/DependencyInjection.cs`
* **Propósito:** Método de extensión para que `Program.cs` registre MediatR, los Pipeline Behaviors y todos los validadores de FluentValidation en una sola línea.

```csharp
using System.Reflection;
using FluentValidation;
using MediatR;
using Microsoft.Extensions.DependencyInjection;
using ECommerce.Application.Common.Behaviors;

namespace ECommerce.Application;

public static class DependencyInjection
{
    public static IServiceCollection AddApplicationServices(this IServiceCollection services)
    {
        var assembly = Assembly.GetExecutingAssembly();

        services.AddValidatorsFromAssembly(assembly);

        services.AddMediatR(cfg =>
        {
            cfg.RegisterServicesFromAssembly(assembly);
            // Descomentar esta línea en la Unidad 05, después de crear ValidationBehavior.cs:
            // cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>));
            cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(TransactionBehavior<,>));
        });

        return services;
    }
}
```

---

### 2. Modelo de Paginación Genérico
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Application/Common/Models/PagedResult.cs`
* **Propósito:** Envoltorio estándar para responder listas de productos paginadas al frontend.

```csharp
namespace ECommerce.Application.Common.Models;

public class PagedResult<T>
{
    public IReadOnlyList<T> Items { get; }
    public int TotalCount { get; }
    public int PageNumber { get; }
    public int PageSize { get; }
    public int TotalPages => (int)Math.Ceiling(TotalCount / (double)PageSize);
    public bool HasPreviousPage => PageNumber > 1;
    public bool HasNextPage => PageNumber < TotalPages;

    public PagedResult(IReadOnlyList<T> items, int totalCount, int pageNumber, int pageSize)
    {
        Items = items;
        TotalCount = totalCount;
        PageNumber = pageNumber;
        PageSize = pageSize;
    }
}
```

---

### 3. Query de Catálogo Paginado con Filtros
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Application/Features/Products/Queries/GetProductsPagedQuery.cs`
* **Propósito:** Define los parámetros de búsqueda, el DTO de respuesta y el Handler que delega la consulta al repositorio.

```csharp
using MediatR;
using ECommerce.Application.Common.Models;
using ECommerce.Application.Interfaces;

namespace ECommerce.Application.Features.Products.Queries;

public record ProductDto(Guid Id, string Name, string Description, decimal Price, int Stock, Guid CategoryId);

public record GetProductsPagedQuery(
    int PageNumber = 1,
    int PageSize = 10,
    Guid? CategoryId = null,
    string? SearchTerm = null,
    decimal? MinPrice = null,
    decimal? MaxPrice = null,
    string? SortBy = "name_asc"
) : IRequest<PagedResult<ProductDto>>;

public class GetProductsPagedQueryHandler : IRequestHandler<GetProductsPagedQuery, PagedResult<ProductDto>>
{
    private readonly IProductRepository _productRepository;

    public GetProductsPagedQueryHandler(IProductRepository productRepository)
    {
        _productRepository = productRepository;
    }

    public async Task<PagedResult<ProductDto>> Handle(GetProductsPagedQuery request, CancellationToken cancellationToken)
    {
        return await _productRepository.GetPagedAsync(request, cancellationToken);
    }
}
```

---

### 4. Comando: Crear Producto (Admin)
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Application/Features/Products/Commands/CreateProductCommand.cs`
* **Propósito:** Permite a un administrador dar de alta un nuevo artículo en el catálogo.

```csharp
using MediatR;
using ECommerce.Application.Interfaces;
using ECommerce.Domain.Entities;

namespace ECommerce.Application.Features.Products.Commands;

public record CreateProductCommand(
    string Name,
    string Description,
    decimal Price,
    int Stock,
    Guid CategoryId
) : IRequest<Guid>;

public class CreateProductCommandHandler : IRequestHandler<CreateProductCommand, Guid>
{
    private readonly IProductRepository _productRepository;
    private readonly IUnitOfWork _unitOfWork;

    public CreateProductCommandHandler(IProductRepository productRepository, IUnitOfWork unitOfWork)
    {
        _productRepository = productRepository;
        _unitOfWork = unitOfWork;
    }

    public async Task<Guid> Handle(CreateProductCommand request, CancellationToken cancellationToken)
    {
        var product = new Product(request.Name, request.Description, request.Price, request.Stock, request.CategoryId);
        await _productRepository.AddAsync(product, cancellationToken);
        await _unitOfWork.SaveChangesAsync(cancellationToken);
        return product.Id;
    }
}
```

---

### 5. Caso de Uso: Agregar Producto al Carrito
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Application/Features/Cart/Commands/AddItemToCartCommand.cs`
* **Propósito:** Comando y manejador para validar stock y guardar o actualizar ítems en el carrito del usuario.

```csharp
using MediatR;
using ECommerce.Domain.Exceptions;
using ECommerce.Application.Interfaces;

namespace ECommerce.Application.Features.Cart.Commands;

public record AddItemToCartCommand(Guid UserId, Guid ProductId, int Quantity) : IRequest;

public class AddItemToCartCommandHandler : IRequestHandler<AddItemToCartCommand>
{
    private readonly ICartRepository _cartRepository;
    private readonly IProductRepository _productRepository;

    public AddItemToCartCommandHandler(ICartRepository cartRepository, IProductRepository productRepository)
    {
        _cartRepository = cartRepository;
        _productRepository = productRepository;
    }

    public async Task Handle(AddItemToCartCommand request, CancellationToken cancellationToken)
    {
        var product = await _productRepository.GetByIdAsync(request.ProductId, cancellationToken)
            ?? throw new KeyNotFoundException($"El producto {request.ProductId} no existe.");

        if (product.Stock < request.Quantity)
            throw new InsufficientStockException(product.Name, product.Stock, request.Quantity);

        var cart = await _cartRepository.GetByUserIdAsync(request.UserId, cancellationToken)
            ?? new Domain.Entities.Cart(request.UserId);

        cart.AddOrUpdateItem(product.Id, product.Name, product.Price, request.Quantity);
        await _cartRepository.SaveAsync(cart, cancellationToken);
    }
}
```

---

### 6. Caso de Uso: Checkout Atómico de Orden
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Application/Features/Orders/Commands/CheckoutOrderCommand.cs`
* **Propósito:** Descuenta stock, genera la orden y vacía el carrito de forma atómica.

```csharp
using MediatR;
using ECommerce.Application.Common.Interfaces;
using ECommerce.Application.Interfaces;
using ECommerce.Domain.Entities;
using ECommerce.Domain.Exceptions;
using ECommerce.Domain.ValueObjects;

namespace ECommerce.Application.Features.Orders.Commands;

public record CheckoutOrderCommand(Guid UserId, Address ShippingAddress) : IRequest<Guid>, ITransactionalRequest;

public class CheckoutOrderCommandHandler : IRequestHandler<CheckoutOrderCommand, Guid>
{
    private readonly ICartRepository _cartRepository;
    private readonly IOrderRepository _orderRepository;
    private readonly IProductRepository _productRepository;

    public CheckoutOrderCommandHandler(
        ICartRepository cartRepository,
        IOrderRepository orderRepository,
        IProductRepository productRepository)
    {
        _cartRepository = cartRepository;
        _orderRepository = orderRepository;
        _productRepository = productRepository;
    }

    public async Task<Guid> Handle(CheckoutOrderCommand request, CancellationToken cancellationToken)
    {
        var cart = await _cartRepository.GetByUserIdAsync(request.UserId, cancellationToken)
            ?? throw new KeyNotFoundException("No se encontró un carrito activo.");

        if (!cart.Items.Any()) throw new EmptyCartException();

        var orderItems = new List<OrderItem>();
        foreach (var item in cart.Items)
        {
            var product = await _productRepository.GetByIdAsync(item.ProductId, cancellationToken)
                ?? throw new KeyNotFoundException($"Producto '{item.ProductName}' no encontrado.");

            product.ReduceStock(item.Quantity);
            await _productRepository.UpdateAsync(product, cancellationToken);

            orderItems.Add(new OrderItem(product.Id, product.Name, item.UnitPrice, item.Quantity));
        }

        var order = Order.Create(request.UserId, request.ShippingAddress, orderItems);
        await _orderRepository.AddAsync(order, cancellationToken);

        cart.Clear();
        await _cartRepository.SaveAsync(cart, cancellationToken);

        return order.Id;
    }
}
```

---

### 7. Interfaz Marcadora y Behavior Transaccional
* **Acción:** Crear dos archivos nuevos.
* **Ruta 1:** `src/ECommerce.Application/Common/Interfaces/ITransactionalRequest.cs`
* **Ruta 2:** `src/ECommerce.Application/Common/Behaviors/TransactionBehavior.cs`
* **Propósito:** Intercepta comandos críticos en MediatR y abre automáticamente una transacción de EF Core que hace rollback si algo falla.

```csharp
// Archivo: src/ECommerce.Application/Common/Interfaces/ITransactionalRequest.cs
namespace ECommerce.Application.Common.Interfaces;

public interface ITransactionalRequest { }
```

```csharp
// Archivo: src/ECommerce.Application/Common/Behaviors/TransactionBehavior.cs
using MediatR;
using ECommerce.Application.Common.Interfaces;
using ECommerce.Application.Interfaces;

namespace ECommerce.Application.Common.Behaviors;

public class TransactionBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
    where TRequest : notnull
{
    private readonly IUnitOfWork _unitOfWork;

    public TransactionBehavior(IUnitOfWork unitOfWork)
    {
        _unitOfWork = unitOfWork;
    }

    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken cancellationToken)
    {
        if (request is not ITransactionalRequest) return await next();

        return await _unitOfWork.ExecuteInTransactionAsync(async () =>
        {
            return await next();
        }, cancellationToken);
    }
}
```

---

### 8. Contratos de Repositorios (Interfaces DIP)
* **Acción:** Crear los 4 archivos de interfaz.
* **Ruta 1:** `src/ECommerce.Application/Interfaces/IProductRepository.cs`
* **Ruta 2:** `src/ECommerce.Application/Interfaces/ICartRepository.cs`
* **Ruta 3:** `src/ECommerce.Application/Interfaces/IOrderRepository.cs`
* **Ruta 4:** `src/ECommerce.Application/Interfaces/IUnitOfWork.cs`

```csharp
// Archivo: src/ECommerce.Application/Interfaces/IProductRepository.cs
using ECommerce.Application.Common.Models;
using ECommerce.Application.Features.Products.Queries;
using ECommerce.Domain.Entities;

namespace ECommerce.Application.Interfaces;

public interface IProductRepository
{
    Task<Product?> GetByIdAsync(Guid id, CancellationToken ct = default);
    Task AddAsync(Product product, CancellationToken ct = default);
    Task UpdateAsync(Product product, CancellationToken ct = default);
    Task<PagedResult<ProductDto>> GetPagedAsync(GetProductsPagedQuery query, CancellationToken ct = default);
}
```

```csharp
// Archivo: src/ECommerce.Application/Interfaces/ICartRepository.cs
using ECommerce.Domain.Entities;

namespace ECommerce.Application.Interfaces;

public interface ICartRepository
{
    Task<Cart?> GetByUserIdAsync(Guid userId, CancellationToken ct = default);
    Task SaveAsync(Cart cart, CancellationToken ct = default);
}
```

```csharp
// Archivo: src/ECommerce.Application/Interfaces/IOrderRepository.cs
using ECommerce.Domain.Entities;

namespace ECommerce.Application.Interfaces;

public interface IOrderRepository
{
    Task AddAsync(Order order, CancellationToken ct = default);
    Task<Order?> GetByIdAsync(Guid id, CancellationToken ct = default);
}
```

```csharp
// Archivo: src/ECommerce.Application/Interfaces/IUnitOfWork.cs
namespace ECommerce.Application.Interfaces;

public interface IUnitOfWork
{
    Task<int> SaveChangesAsync(CancellationToken ct = default);
    Task<T> ExecuteInTransactionAsync<T>(Func<Task<T>> action, CancellationToken ct = default);
}
```
