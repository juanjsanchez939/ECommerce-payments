# 05. Manejo Global de Errores y Validaciones

> **Materia:** Backend · Tercer Año (2026) · `.NET 10`  
> **Objetivo de la Unidad:** Construir una API robusta y profesional eliminando los `try/catch` dispersos, adoptando el estándar RFC 7807 (`ProblemDetails`), la interfaz `IExceptionHandler` de ASP.NET Core (.NET 10) y validaciones automáticas con `FluentValidation` en el pipeline de MediatR.

---

## PARTE 1: DEFINICIONES ESENCIALES (Teoría para Exámenes)

### 1. El Problema del `try/catch` Disperso
* **Antipatrón común:** Colocar un bloque `try/catch` dentro de cada método de cada controlador.
* **Problemas que genera:**
  1. **Código duplicado:** Enorme boilerplate repetido en toda la API.
  2. **Inconsistencia:** Un controlador devuelve `{ "error": "msg" }`, otro devuelve `{ "mensaje": "error" }` y otro devuelve un string plano.
  3. **Fuga de seguridad:** Un `catch (Exception ex)` genérico puede devolver el stacktrace o detalles de la base de datos a clientes externos maliciosos.

### 2. Manejo Centralizado de Excepciones en .NET 10 (`IExceptionHandler`)
Introducida a partir de .NET 8 y estándar oficial en **.NET 10**, la interfaz `IExceptionHandler` centraliza la captura de errores en el pipeline HTTP:
* Se registra con `builder.Services.AddExceptionHandler<GlobalExceptionHandler>()`.
* Intercepta **cualquier excepción no capturada** ocurrida en cualquier capa (Dominio, Aplicación, Infraestructura o Controladores).
* Mapea el tipo de excepción al código de estado HTTP correspondiente (`400`, `404`, `422`, `500`).

---

### 3. Estándar RFC 7807: `ProblemDetails`
Es la especificación oficial de la IETF para representar errores legibles por máquinas y humanos en respuestas HTTP.

**Estructura obligatoria de un ProblemDetails:**
```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "detail": "El precio del producto debe ser mayor a 0.",
  "instance": "/api/products",
  "errors": {
    "Price": ["El precio debe ser mayor a 0."]
  }
}
```

---

### 4. `FluentValidation` vs Data Annotations

| Característica | Data Annotations (`[Required]`, `[Range]`) | `FluentValidation` |
| :--- | :--- | :--- |
| **Ubicación** | Atributos decorando las propiedades del DTO. | Clases separadas (`AbstractValidator<T>`). |
| **Separación de responsabilidades** | Viola SRP (el DTO define la estructura y sus propias reglas). | Respeta SRP (el DTO solo transporta datos; el validador valida). |
| **Reglas complejas y BD** | Muy difícil de implementar validaciones condicionales. | Soporta lógica condicional (`When()`), dependencias e inyecciones. |
| **Mantenibilidad** | DTOs sobrecargados de anotaciones difíciles de leer. | Código C# fluido, limpio, testeable con unit tests. |

---

## PARTE 2: MAPA DE ARCHIVOS A CREAR EN EL PROYECTO

En esta unidad vas a crear archivos repartidos entre `ECommerce.WebApi` (para el middleware de captura de errores) y `ECommerce.Application` (para los validadores automáticos):

```text
src/
├── ECommerce.WebApi/
│   └── Middlewares/
│       └── GlobalExceptionHandler.cs            👈 Archivo 1: Middleware RFC 7807 (.NET 10)
│
└── ECommerce.Application/
    ├── Common/
    │   └── Behaviors/
    │       └── ValidationBehavior.cs            👈 Archivo 2: Validador automático MediatR
    └── Features/
        ├── Products/
        │   └── Validators/
        │       └── CreateProductCommandValidator.cs 👈 Archivo 3: Validador de producto
        └── Cart/
            └── Validators/
                └── AddItemToCartCommandValidator.cs 👈 Archivo 4: Validador de carrito
```

---

## PARTE 3: CÓDIGO C# CON RUTA EXACTA DE CADA ARCHIVO

### 1. Manejador Global de Excepciones (.NET 10)
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.WebApi/Middlewares/GlobalExceptionHandler.cs`
* **Propósito:** Intercepta todas las excepciones de la API y las transforma en respuestas HTTP RFC 7807 (`ProblemDetails`).

```csharp
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Mvc;
using FluentValidation;
using ECommerce.Domain.Exceptions;

namespace ECommerce.WebApi.Middlewares;

public class GlobalExceptionHandler : IExceptionHandler
{
    private readonly ILogger<GlobalExceptionHandler> _logger;

    public GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger)
    {
        _logger = logger;
    }

    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        _logger.LogError(exception, "Ocurrió un error no controlado: {Message}", exception.Message);

        var problemDetails = new ProblemDetails
        {
            Instance = httpContext.Request.Path
        };

        switch (exception)
        {
            // Errores de validación de FluentValidation -> 400 Bad Request
            case ValidationException valEx:
                problemDetails.Title = "Error de validación en la solicitud.";
                problemDetails.Status = StatusCodes.Status400BadRequest;
                problemDetails.Detail = "Uno o más campos contienen errores.";
                problemDetails.Extensions["errors"] = valEx.Errors
                    .GroupBy(e => e.PropertyName)
                    .ToDictionary(g => g.Key, g => g.Select(e => e.ErrorMessage).ToArray());
                break;

            // Recurso no encontrado -> 404 Not Found
            case KeyNotFoundException notFoundEx:
                problemDetails.Title = "Recurso no encontrado.";
                problemDetails.Status = StatusCodes.Status404NotFound;
                problemDetails.Detail = notFoundEx.Message;
                break;

            // Violaciones de reglas del negocio (Stock insuficiente, etc.) -> 422 Unprocessable Entity
            case DomainException domainEx:
                problemDetails.Title = "Violación de regla de negocio.";
                problemDetails.Status = StatusCodes.Status422UnprocessableEntity;
                problemDetails.Detail = domainEx.Message;
                break;

            // Error técnico o de servidor no controlado -> 500 Internal Server Error
            default:
                problemDetails.Title = "Error interno del servidor.";
                problemDetails.Status = StatusCodes.Status500InternalServerError;
                problemDetails.Detail = "Ocurrió un error inesperado. Por favor contacte al soporte.";
                break;
        }

        httpContext.Response.StatusCode = problemDetails.Status.Value;
        httpContext.Response.ContentType = "application/problem+json";

        await httpContext.Response.WriteAsJsonAsync(problemDetails, cancellationToken);
        return true;
    }
}
```

---

### 2. Validador Automático en MediatR (`ValidationBehavior.cs`)
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Application/Common/Behaviors/ValidationBehavior.cs`
* **Propósito:** Intercepta cada comando antes de que llegue a su Handler. Si las reglas fallan, corta la ejecución lanzando `ValidationException` que luego el middleware convierte en 400 Bad Request.

```csharp
using MediatR;
using FluentValidation;

namespace ECommerce.Application.Common.Behaviors;

public class ValidationBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
    where TRequest : notnull
{
    private readonly IEnumerable<IValidator<TRequest>> _validators;

    public ValidationBehavior(IEnumerable<IValidator<TRequest>> validators)
    {
        _validators = validators;
    }

    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken cancellationToken)
    {
        if (_validators.Any())
        {
            var context = new ValidationContext<TRequest>(request);

            var validationResults = await Task.WhenAll(
                _validators.Select(v => v.ValidateAsync(context, cancellationToken)));

            var failures = validationResults
                .SelectMany(r => r.Errors)
                .Where(f => f != null)
                .ToList();

            if (failures.Count != 0)
                throw new ValidationException(failures);
        }

        return await next();
    }
}
```

> ✅ **Paso siguiente:** Una vez creado este archivo, abrí `src/ECommerce.Application/DependencyInjection.cs` (de la Unidad 03) y **descomentá** la línea:
> ```csharp
> cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>));
> ```

---

### 3. Validador para Crear Producto (`CreateProductCommandValidator.cs`)
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Application/Features/Products/Validators/CreateProductCommandValidator.cs`
* **Propósito:** Valida que el nombre no esté vacío, el precio sea mayor a cero y el stock no sea negativo.

```csharp
using FluentValidation;
using ECommerce.Application.Features.Products.Commands;

namespace ECommerce.Application.Features.Products.Validators;

public class CreateProductCommandValidator : AbstractValidator<CreateProductCommand>
{
    public CreateProductCommandValidator()
    {
        RuleFor(p => p.Name)
            .NotEmpty().WithMessage("El nombre del producto es obligatorio.")
            .MaximumLength(150).WithMessage("El nombre no puede superar los 150 caracteres.");

        RuleFor(p => p.Price)
            .GreaterThan(0).WithMessage("El precio debe ser estrictamente mayor a $0.");

        RuleFor(p => p.Stock)
            .GreaterThanOrEqualTo(0).WithMessage("El stock inicial no puede ser negativo.");

        RuleFor(p => p.CategoryId)
            .NotEmpty().WithMessage("La categoría del producto es obligatoria.");
    }
}
```

---

### 4. Validador para Agregar al Carrito (`AddItemToCartCommandValidator.cs`)
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Application/Features/Cart/Validators/AddItemToCartCommandValidator.cs`
* **Propósito:** Valida que la cantidad a comprar sea de al menos 1 unidad y no supere un tope razonable.

```csharp
using FluentValidation;
using ECommerce.Application.Features.Cart.Commands;

namespace ECommerce.Application.Features.Cart.Validators;

public class AddItemToCartCommandValidator : AbstractValidator<AddItemToCartCommand>
{
    public AddItemToCartCommandValidator()
    {
        RuleFor(x => x.UserId)
            .NotEmpty().WithMessage("El ID de usuario es obligatorio.");

        RuleFor(x => x.ProductId)
            .NotEmpty().WithMessage("El ID del producto es obligatorio.");

        RuleFor(x => x.Quantity)
            .GreaterThan(0).WithMessage("La cantidad a agregar debe ser al menos 1 unidad.")
            .LessThanOrEqualTo(50).WithMessage("No se pueden agregar más de 50 unidades del mismo producto de una sola vez.");
    }
}
```
