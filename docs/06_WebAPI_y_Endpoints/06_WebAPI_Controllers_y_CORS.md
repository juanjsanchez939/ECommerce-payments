# 06. Web API: Controladores, CORS y OpenAPI (.NET 10)

> **Capa:** Presentación / Web API (`ECommerce.WebApi` · `.NET 10`)  
> **Dependencias:** `ECommerce.Application`, `ECommerce.Infrastructure`, `Microsoft.AspNetCore.OpenApi` (incluido en plantilla), `Scalar.AspNetCore` (o `Swashbuckle.AspNetCore.SwaggerUI`), `Microsoft.AspNetCore.Authentication.JwtBearer`.  
> **Objetivo:** Configurar `Program.cs` como Composition Root en .NET 10, habilitar CORS para el frontend (React, Vite, Angular), configurar la documentación interactiva OpenAPI y exponer los controladores RESTful.

---

## PARTE 1: DEFINICIONES ESENCIALES (Teoría para Exámenes)

### 1. ¿Qué es ASP.NET Core (.NET 10 LTS)?
* Plataforma moderna, multiplataforma y versión **LTS** (*Long Term Support*, soporte garantizado hasta noviembre 2028) diseñada específicamente para construir APIs RESTful y servicios web de alto rendimiento.

### 2. Controllers vs Minimal APIs

| Criterio | Controllers (Clásicos) | Minimal APIs (Modernas) |
| :--- | :--- | :--- |
| **Sintaxis** | Heredan de `ControllerBase`, atributos `[HttpGet]`, `[ApiController]`. | Definidos con expresiones lambda en `app.MapGet()`, `app.MapPost()`. |
| **Organización** | Clases agrupadas por recurso (`ProductsController.cs`, `OrdersController.cs`). | Mapeados en `Program.cs` o métodos de extensión. |
| **Para E-Commerce** | **Recomendado:** Permite agrupar rutas, filtros, documentación y autorización por recurso de forma clara y escalable. |

### 3. Ciclos de Vida en Inyección de Dependencias (DI)
1. **Transient (`AddTransient`):** Se crea una nueva instancia **cada vez que se solicita**. Para servicios livianos y sin estado.
2. **Scoped (`AddScoped`):** Se crea una sola instancia **por cada petición HTTP**. Es el ciclo de vida de **`DbContext` y Repositorios**.
3. **Singleton (`AddSingleton`):** Se crea una sola vez y vive durante **toda la ejecución de la aplicación**. Para caches y generadores de tokens.

### 4. El Pipeline de Middleware
El orden de los middlewares en `Program.cs` es estrictamente secuencial:
1. `UseExceptionHandler` (captura errores de todo el pipeline).
2. `UseHttpsRedirection`.
3. `UseCors` (debe ir antes de autenticación para no bloquear pre-flights `OPTIONS`).
4. `UseAuthentication` (identifica al usuario).
5. `UseAuthorization` (valida permisos y roles).
6. `MapControllers` (enruta hacia los controladores).

### 5. OpenAPI y Scalar / Swagger UI en .NET 10
* **Cambio clave en .NET 10:** La plantilla `dotnet new webapi` ya **no instala `Swashbuckle.AspNetCore`**. En su lugar incluye soporte nativo oficial mediante `Microsoft.AspNetCore.OpenApi` (`AddOpenApi()` y `MapOpenApi()`), que genera el esquema en `/openapi/v1.json`.
* Para probar endpoints visualmente desde el navegador se conecta ese JSON a **Scalar** (`/scalar/v1`, estándar moderno en .NET 10) o a la interfaz clásica de **Swagger UI** (`/swagger`).

---

## PARTE 2: PAQUETES NUGET EN POWERSHELL (.NET 10)

Ejecutá estos comandos desde la raíz de tu solución:

```powershell
# 1. Soporte de autenticación JWT Bearer (.NET 10 — fijando 10.0.15 para no bajar la versión de .NET 11)
dotnet add src/ECommerce.WebApi package Microsoft.AspNetCore.Authentication.JwtBearer --version 10.0.15

# 2. Interfaz interactiva moderna para probar la API en .NET 10 (Scalar)
dotnet add src/ECommerce.WebApi package Scalar.AspNetCore

# (Opcional) Si tu profesor pide específicamente la UI clásica de Swagger en /swagger:
# dotnet add src/ECommerce.WebApi package Swashbuckle.AspNetCore.SwaggerUI
```

---

## PARTE 3: MAPA DE ARCHIVOS A CREAR O EDITAR EN EL PROYECTO

Dentro del proyecto `src/ECommerce.WebApi/`, vas a trabajar sobre los siguientes archivos:

```text
src/
└── ECommerce.WebApi/
    ├── Program.cs                                  👈 Archivo 1: Configuración de inicio (Editar)
    └── Controllers/
        ├── ProductsController.cs                   👈 Archivo 2: Endpoints catálogo
        ├── CartController.cs                       👈 Archivo 3: Endpoints carrito
        └── OrdersController.cs                     👈 Archivo 4: Endpoints compras
```

---

## PARTE 4: CÓDIGO C# CON RUTA EXACTA DE CADA ARCHIVO

### 1. Punto de Entrada y Configuración General
* **Acción:** Reemplazar el contenido del archivo generado por defecto.
* **Ruta exacta:** `src/ECommerce.WebApi/Program.cs`
* **Propósito:** Conecta todas las capas (`Application` e `Infrastructure`), habilita CORS para React/Vite, configura JWT Bearer, OpenAPI + Scalar y define el pipeline HTTP.

```csharp
using System.Text;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;
using Scalar.AspNetCore;
using ECommerce.Application;
using ECommerce.Infrastructure;
using ECommerce.WebApi.Middlewares;

var builder = WebApplication.CreateBuilder(args);

// 1. Registro de servicios de Clean Architecture (Unidades 03 y 04)
builder.Services.AddApplicationServices();
builder.Services.AddInfrastructureServices(builder.Configuration);

// 2. Controladores y OpenAPI nativo de .NET 10
builder.Services.AddControllers();
builder.Services.AddOpenApi();

// 3. Política de CORS para clientes Frontend (React / Vite / Angular)
const string FrontendPolicy = "FrontendPolicy";
builder.Services.AddCors(options =>
{
    options.AddPolicy(FrontendPolicy, policy =>
    {
        policy.WithOrigins(
                "http://localhost:3000",   // Next.js / Create React App
                "http://localhost:5173",   // Vite (React / Vue)
                "http://localhost:4200"    // Angular
            )
            .AllowAnyHeader()
            .AllowAnyMethod()
            .AllowCredentials();
    });
});

// 4. Autenticación con JWT Bearer
var jwtKey = builder.Configuration["Jwt:Key"]
    ?? throw new InvalidOperationException("Clave JWT no configurada. Ejecutá los comandos de dotnet user-secrets de la Unidad 07.");

builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidAudience = builder.Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwtKey)),
            ClockSkew = TimeSpan.Zero
        };
    });

builder.Services.AddAuthorization();

// 5. Manejo global de excepciones (Unidad 05)
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddProblemDetails();

var app = builder.Build();

// 6. Documentación interactiva en Desarrollo (.NET 10)
if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();            // Genera /openapi/v1.json
    app.MapScalarApiReference(); // UI interactiva en /scalar/v1 (permite enviar Bearer Token directo)

    // Si preferís Swagger UI clásico (instalando Swashbuckle.AspNetCore.SwaggerUI):
    // app.UseSwaggerUI(options => options.SwaggerEndpoint("/openapi/v1.json", "E-Commerce API v1"));
}

app.UseExceptionHandler();
app.UseHttpsRedirection();
app.UseCors(FrontendPolicy); // CORS antes de Auth
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

---

### 2. Controlador de Catálogo de Productos
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.WebApi/Controllers/ProductsController.cs`
* **Propósito:** Expone `GET /api/products` (paginado y filtrado) y `POST /api/products` (solo accesible para Admin).

```csharp
using MediatR;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using ECommerce.Application.Features.Products.Commands;
using ECommerce.Application.Features.Products.Queries;

namespace ECommerce.WebApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IMediator _mediator;

    public ProductsController(IMediator mediator)
    {
        _mediator = mediator;
    }

    [HttpGet]
    public async Task<IActionResult> GetPaged([FromQuery] GetProductsPagedQuery query)
    {
        var result = await _mediator.Send(query);
        return Ok(result);
    }

    [HttpPost]
    [Authorize(Roles = "Admin")]
    public async Task<IActionResult> Create([FromBody] CreateProductCommand command)
    {
        var id = await _mediator.Send(command);
        return Created($"/api/products/{id}", new { Id = id });
    }
}
```

---

### 3. Controlador de Carrito de Compras
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.WebApi/Controllers/CartController.cs`
* **Propósito:** Expone `POST /api/cart/items` para que usuarios autenticados agreguen productos a su carrito.

```csharp
using System.Security.Claims;
using MediatR;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using ECommerce.Application.Features.Cart.Commands;

namespace ECommerce.WebApi.Controllers;

[ApiController]
[Route("api/[controller]")]
[Authorize]
public class CartController : ControllerBase
{
    private readonly IMediator _mediator;

    public CartController(IMediator mediator)
    {
        _mediator = mediator;
    }

    private Guid GetCurrentUserId() =>
        Guid.Parse(User.FindFirst(ClaimTypes.NameIdentifier)!.Value);

    [HttpPost("items")]
    public async Task<IActionResult> AddItem([FromBody] AddItemDto dto)
    {
        var userId = GetCurrentUserId();
        await _mediator.Send(new AddItemToCartCommand(userId, dto.ProductId, dto.Quantity));
        return Ok(new { message = "Producto agregado al carrito con éxito." });
    }
}

public record AddItemDto(Guid ProductId, int Quantity);
```

---

### 4. Controlador de Checkout y Consulta de Órdenes
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.WebApi/Controllers/OrdersController.cs`
* **Propósito:** Expone `POST /api/orders/checkout` para finalizar la compra y `GET /api/orders/{id}` con validación de pertenencia (ver Unidad 07).

```csharp
using System.Security.Claims;
using MediatR;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using ECommerce.Application.Features.Orders.Commands;
using ECommerce.Application.Interfaces;
using ECommerce.Domain.ValueObjects;

namespace ECommerce.WebApi.Controllers;

[ApiController]
[Route("api/[controller]")]
[Authorize]
public class OrdersController : ControllerBase
{
    private readonly IMediator _mediator;
    private readonly IOrderRepository _orderRepository;

    public OrdersController(IMediator mediator, IOrderRepository orderRepository)
    {
        _mediator = mediator;
        _orderRepository = orderRepository;
    }

    [HttpPost("checkout")]
    public async Task<IActionResult> Checkout([FromBody] Address shippingAddress)
    {
        var userId = Guid.Parse(User.FindFirst(ClaimTypes.NameIdentifier)!.Value);
        var orderId = await _mediator.Send(new CheckoutOrderCommand(userId, shippingAddress));
        return Created($"/api/orders/{orderId}", new { OrderId = orderId });
    }

    [HttpGet("{id:guid}")]
    public async Task<IActionResult> GetById(Guid id)
    {
        var order = await _orderRepository.GetByIdAsync(id);
        if (order == null) return NotFound();

        var currentUserId = Guid.Parse(User.FindFirst(ClaimTypes.NameIdentifier)!.Value);
        var isAdmin = User.IsInRole("Admin");

        // Regla de pertenencia: un cliente solo puede ver sus propias compras
        if (!isAdmin && order.UserId != currentUserId)
            return Forbid();

        return Ok(order);
    }
}
```
