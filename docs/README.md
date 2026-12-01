# Guía Maestra de Estudio y Construcción: E-Commerce API (.NET 10 LTS)

> **Materia:** Backend · Tecnicatura Universitaria en Desarrollo de Software (UCCuyo, 2026)  
> **SDK:** **.NET 10 LTS (`net10.0`)** · **C# 14** · **EF Core 10**  
> **Enfoque:** Clean Architecture, CQRS con MediatR, Entity Framework Core 10, FluentValidation, OpenAPI + Scalar y Seguridad JWT.

---

## 🗺️ Mapa Completo de Estudio por Unidad (Orden 01 a 07)

Cada carpeta de documentación corresponde a una fase de desarrollo y contiene **un único documento maestro** con la teoría esencial para exámenes, los comandos PowerShell para `.NET 10`, el mapa de archivos a crear y el código C# listo para implementar:

```text
backend/
└── docs/
    ├── 01_Fundamentos_y_Arquitectura/
    │   └── 01_Fundamentos_y_Clean_Architecture.md
    │
    ├── 02_Capa_Dominio/
    │   └── 02_Capa_Dominio_y_Modelado_Ecommerce.md
    │
    ├── 03_Capa_Aplicacion/
    │   └── 03_Capa_Aplicacion_CQRS_y_MediatR.md
    │
    ├── 04_Infraestructura_y_Persistencia/
    │   └── 04_Infraestructura_EFCore_y_Migraciones.md
    │
    ├── 05_ManejoErrores_y_Validaciones/
    │   └── 05_Manejo_Errores_y_Validaciones.md
    │
    ├── 06_WebAPI_y_Endpoints/
    │   └── 06_WebAPI_Controllers_y_CORS.md
    │
    ├── 07_Seguridad_y_JWT/
    │   └── 07_Seguridad_Autenticacion_y_JWT.md
    │
    └── README.md
```

---

## 🏗️ Mapa de Archivos y Rutas Exactas en el Proyecto (`src/`)

Cuando comiences a programar la solución en `.NET 10`, cada archivo se ubica en las siguientes rutas exactas:

```text
ECommerce.slnx                                 👈 Solución .NET 10 (Unidad 01)
src/
├── ECommerce.Domain/                          👈 Unidad 02
│   ├── Enums/
│   │   └── OrderStatus.cs
│   ├── ValueObjects/
│   │   └── Address.cs
│   ├── Exceptions/
│   │   └── DomainExceptions.cs
│   └── Entities/
│       ├── Product.cs
│       ├── Cart.cs
│       └── Order.cs
│
├── ECommerce.Application/                     👈 Unidad 03 y 05
│   ├── DependencyInjection.cs
│   ├── Common/
│   │   ├── Models/
│   │   │   └── PagedResult.cs
│   │   ├── Interfaces/
│   │   │   └── ITransactionalRequest.cs
│   │   └── Behaviors/
│   │       ├── TransactionBehavior.cs
│   │       └── ValidationBehavior.cs
│   ├── Interfaces/
│   │   ├── IProductRepository.cs
│   │   ├── ICartRepository.cs
│   │   ├── IOrderRepository.cs
│   │   └── IUnitOfWork.cs
│   └── Features/
│       ├── Products/
│       │   ├── Commands/CreateProductCommand.cs
│       │   ├── Queries/GetProductsPagedQuery.cs
│       │   └── Validators/CreateProductCommandValidator.cs
│       ├── Cart/
│       │   ├── Commands/AddItemToCartCommand.cs
│       │   └── Validators/AddItemToCartCommandValidator.cs
│       └── Orders/
│           └── Commands/CheckoutOrderCommand.cs
│
├── ECommerce.Infrastructure/                  👈 Unidad 04 y 07
│   ├── DependencyInjection.cs
│   ├── Persistence/
│   │   ├── ApplicationDbContext.cs
│   │   ├── UnitOfWork.cs
│   │   ├── Configurations/
│   │   │   ├── ProductConfiguration.cs
│   │   │   ├── CartConfiguration.cs
│   │   │   └── OrderConfiguration.cs
│   │   └── Repositories/
│   │       ├── ProductRepository.cs
│   │       ├── CartRepository.cs
│   │       └── OrderRepository.cs
│   └── Security/
│       ├── PasswordHasher.cs
│       └── TokenService.cs
│
└── ECommerce.WebApi/                          👈 Unidad 05 y 06
    ├── Program.cs
    ├── Middlewares/
    │   └── GlobalExceptionHandler.cs
    └── Controllers/
        ├── ProductsController.cs
        ├── CartController.cs
        └── OrdersController.cs
```

---

## 📚 Enlaces Directos a los Documentos Maestros

| N° | Carpeta | Documento Maestro | Lo que explica y contiene |
| :---: | :--- | :--- | :--- |
| **01** | `01_Fundamentos_y_Arquitectura/` | [01_Fundamentos_y_Clean_Architecture.md](file:///c:/Users/juan-dev/Desktop/backend/docs/01_Fundamentos_y_Arquitectura/01_Fundamentos_y_Clean_Architecture.md) | **SOLID**, Clean Architecture y comandos PowerShell para crear la solución `ECommerce.slnx` en **.NET 10**. |
| **02** | `02_Capa_Dominio/` | [02_Capa_Dominio_y_Modelado_Ecommerce.md](file:///c:/Users/juan-dev/Desktop/backend/docs/02_Capa_Dominio/02_Capa_Dominio_y_Modelado_Ecommerce.md) | **Entidades vs Value Objects**, **Modelo Rico** y código de `Product`, `Cart`, `Order` y `Address` en `src/ECommerce.Domain/`. |
| **03** | `03_Capa_Aplicacion/` | [03_Capa_Aplicacion_CQRS_y_MediatR.md](file:///c:/Users/juan-dev/Desktop/backend/docs/03_Capa_Aplicacion/03_Capa_Aplicacion_CQRS_y_MediatR.md) | **CQRS**, **MediatR (12.4.1)**, `DependencyInjection.cs`, DTOs, catálogo paginado y `TransactionBehavior` en `src/ECommerce.Application/`. |
| **04** | `04_Infraestructura_y_Persistencia/` | [04_Infraestructura_EFCore_y_Migraciones.md](file:///c:/Users/juan-dev/Desktop/backend/docs/04_Infraestructura_y_Persistencia/04_Infraestructura_EFCore_y_Migraciones.md) | **EF Core 10**, Fluent API, `ApplicationDbContext`, migraciones Code-First, `UnitOfWork`, repositorios y concurrencia en `src/ECommerce.Infrastructure/`. |
| **05** | `05_ManejoErrores_y_Validaciones/` | [05_Manejo_Errores_y_Validaciones.md](file:///c:/Users/juan-dev/Desktop/backend/docs/05_ManejoErrores_y_Validaciones/05_Manejo_Errores_y_Validaciones.md) | `IExceptionHandler`, estándar **RFC 7807 (`ProblemDetails`)** y validadores automáticos con **FluentValidation**. |
| **06** | `06_WebAPI_y_Endpoints/` | [06_WebAPI_Controllers_y_CORS.md](file:///c:/Users/juan-dev/Desktop/backend/docs/06_WebAPI_y_Endpoints/06_WebAPI_Controllers_y_CORS.md) | **Controllers vs Minimal APIs**, Inyección de Dependencias, `Program.cs`, CORS y **OpenAPI + Scalar / Swagger UI** de **.NET 10** en `src/ECommerce.WebApi/`. |
| **07** | `07_Seguridad_y_JWT/` | [07_Seguridad_Autenticacion_y_JWT.md](file:///c:/Users/juan-dev/Desktop/backend/docs/07_Seguridad_y_JWT/07_Seguridad_Autenticacion_y_JWT.md) | **Autenticación vs Autorización**, JWT, hasheo con **BCrypt**, `User Secrets` y validación de pertenencia. |

---

## 📦 Matriz de Paquetes NuGet Verificados para `.NET 10` (`net10.0`)

Todos estos paquetes fueron verificados contra NuGet para evitar errores `NU1202` con versiones de `.NET 11`:

| Proyecto | Paquete NuGet | Versión recomendada (`net10.0`) | Motivo |
| :--- | :--- | :---: | :--- |
| **`ECommerce.Domain`** | *(Ninguno)* | — | Dominio 100% puro sin dependencias externas. |
| **`ECommerce.Application`** | `MediatR` | `--version 12.4.1` | Última versión gratuita Apache 2.0 compatible con `.NET 10`. |
| **`ECommerce.Application`** | `FluentValidation` | Última estable (`12.x`) | Compatible con `net10.0`. |
| **`ECommerce.Application`** | `FluentValidation.DependencyInjectionExtensions` | Última estable (`12.x`) | Compatible con `net10.0`. |
| **`ECommerce.Infrastructure`** | `Microsoft.EntityFrameworkCore` | `--version 10.0.15` | ⚠️ Fijar `10.0.15` para que NuGet no baje la `11.0.0`. |
| **`ECommerce.Infrastructure`** | `Microsoft.EntityFrameworkCore.SqlServer` *(o `Sqlite`)* | `--version 10.0.15` | ⚠️ Fijar `10.0.15`. |
| **`ECommerce.Infrastructure`** | `Microsoft.EntityFrameworkCore.Tools` | `--version 10.0.15` | ⚠️ Fijar `10.0.15`. |
| **`ECommerce.Infrastructure`** | `Microsoft.Extensions.Configuration.Abstractions` | `--version 10.0.15` | ⚠️ Fijar `10.0.15` (necesario para `IConfiguration`). |
| **`ECommerce.Infrastructure`** | `BCrypt.Net-Next` | Última estable (`4.x`) | Compatible con `net10.0`. |
| **`ECommerce.Infrastructure`** | `System.IdentityModel.Tokens.Jwt` | Última estable (`8.x`) | Compatible con `net10.0`. |
| **`ECommerce.WebApi`** | `Microsoft.AspNetCore.OpenApi` | `10.0.15` *(ya viene)* | Incluido en la plantilla `dotnet new webapi`. |
| **`ECommerce.WebApi`** | `Microsoft.EntityFrameworkCore.Design` | `--version 10.0.15` | ⚠️ Fijar `10.0.15` (requerido por `dotnet ef`). |
| **`ECommerce.WebApi`** | `Microsoft.AspNetCore.Authentication.JwtBearer` | `--version 10.0.15` | ⚠️ Fijar `10.0.15`. |
| **`ECommerce.WebApi`** | `Scalar.AspNetCore` *(o `Swashbuckle.AspNetCore.SwaggerUI`)* | Última estable | Compatible con `net10.0`. |
| **Global CLI** | `dotnet-ef` | `--version 10.0.15` | Herramienta global de migraciones para `.NET 10`. |

---

## 💡 Cómo Estudiar y Construir el E-Commerce
1. **Seguí el orden 01 al 07:** Cada fase se apoya sobre la anterior sin dependencias circulares.
2. **Dentro de cada archivo:**
   * La **Parte 1** te da las definiciones formales para aprobar parciales y finales.
   * Los comandos de PowerShell instalan todos los paquetes NuGet necesarios para **.NET 10**.
   * Cada bloque de código indica la **ruta exacta** del archivo a crear o editar.
