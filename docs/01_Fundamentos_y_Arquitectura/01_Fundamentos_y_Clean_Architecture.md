# 01. Fundamentos y Arquitectura de Software

> **Materia:** Backend · Tercer Año (2026)  
> **SDK:** .NET 10 LTS (`net10.0`)  
> **Objetivo de la Unidad:** Comprender los principios de diseño de software (SOLID), estilos arquitectónicos y la estructura de **Clean Architecture** aplicada a un E-Commerce en .NET 10.

---

## PARTE 1: DEFINICIONES ESENCIALES (Teoría para Exámenes)

### 1. ¿Qué es una Arquitectura de Software?
* **Definición clásica (Martin Fowler):** *"Son las decisiones de diseño que resultan difíciles y costosas de cambiar una vez que el sistema está en desarrollo"*.
* **Objetivo principal (Uncle Bob - Robert C. Martin):** *"Minimizar los recursos humanos necesarios para construir y mantener el sistema"*.
* **Qué NO es arquitectura:** No es el lenguaje (C#), ni el framework (ASP.NET), ni la base de datos (SQL Server/PostgreSQL). La arquitectura es la **forma en que organizamos los componentes y sus dependencias**.

### 2. Cohesión y Acoplamiento
* **Acoplamiento (Coupling):** Nivel de dependencia entre dos módulos.  
  * *Bajo acoplamiento (Deseado):* Un cambio en el motor de base de datos no rompe la lógica de cálculo de precios del e-commerce.
* **Cohesión (Cohesion):** Grado en que las responsabilidades dentro de un módulo están relacionadas entre sí.  
  * *Alta cohesión (Deseada):* Un módulo de pagos solo se encarga de procesar pagos, no de enviar emails ni validar stock.

### 3. Monolito vs Microservicios
* **Monolito:** Todo el sistema se compila y despliega en una única unidad ejecutable.
  * *Ventajas:* Fácil de desarrollar, probar y desplegar; menor latencia; ideal para arrancar un e-commerce.
  * *Riesgo:* Si no se estructura bien, se convierte en un "Gran Lodo" (*Big Ball of Mud*).
* **Microservicios:** Múltiples servicios pequeños e independientes que se comunican por red (HTTP/gRPC/Colas).
  * *Trade-off:* Resuelve escalabilidad organizativa en empresas grandes, pero agrega enorme complejidad operativa, de red y consistencia de datos.
* **Elección para el proyecto:** **Monolito Modular con Clean Architecture**. Todo corre en un solo proceso, pero el código está estrictamente dividido en capas independientes.

---

### 4. Principios SOLID (Aplicados a E-Commerce)

| Letra | Principio | Significado | Ejemplo en el E-Commerce |
| :---: | :--- | :--- | :--- |
| **S** | **Single Responsibility (SRP)** | Una clase debe tener una única razón para cambiar. | `OrderCalculator` solo calcula subtotales e impuestos. No guarda en la BD ni envía correos. |
| **O** | **Open/Closed (OCP)** | Abierto a la extensión, cerrado a la modificación. | Agregar un nuevo medio de pago (PayPal/MercadoPago) implementando una interfaz `IPaymentGateway` sin tocar el código de la orden. |
| **L** | **Liskov Substitution (LSP)** | Las subclases deben poder sustituir a sus clases base sin romper el programa. | Cualquier implementación de `IRepository<Product>` (SQL Server, InMemory para tests) debe comportarse igual sin romper los casos de uso. |
| **I** | **Interface Segregation (ISP)** | Es mejor tener muchas interfaces pequeñas y específicas que una sola interfaz "gorda". | Dividir `IProductReader` (lectura para catálogo) de `IProductWriter` (escritura para panel admin), en vez de obligar al cliente a implementar métodos que no usa. |
| **D** | **Dependency Inversion (DIP)** | Los módulos de alto nivel no deben depender de los de bajo nivel; ambos dependen de abstracciones. | La capa de **Aplicación** define la interfaz `IProductRepository`, y la capa de **Infraestructura** la implementa usando Entity Framework Core. |

---

### 5. Clean Architecture (Arquitectura Limpia)

Clean Architecture organiza el software en **capas concéntricas**, separando la lógica del negocio de los detalles técnicos y tecnológicos.

```mermaid
flowchart TD
    subgraph UI ["Capa Externa: Web API / Presentación"]
        subgraph Infra ["Capa Externa: Infraestructura (EF Core, BD, Email)"]
            subgraph App ["Capa Interna: Aplicación (Casos de Uso, CQRS)"]
                subgraph Domain ["Núcleo: Dominio (Entidades, Reglas, Enums)"]
                end
            end
        end
    end
    UI --> App
    Infra --> App
    App --> Domain
```

#### Las 4 Capas:
1. **Dominio (`Domain`):** El centro del sistema. Contiene entidades (`Product`, `Order`), objetos de valor y reglas puras del negocio. No conoce nada externo (ni BD, ni HTTP, ni librerías).
2. **Aplicación (`Application`):** Casos de uso del sistema (`CreateOrder`, `GetProducts`). Define contratos/interfaces y orquesta el flujo de datos.
3. **Infraestructura (`Infrastructure`):** Detalles tecnológicos: Entity Framework Core, SQL Server, clientes de correo o pasarelas de pago. Implementa los contratos definidos por Aplicación.
4. **Presentación / Web API (`WebApi`):** Punto de entrada. Controladores HTTP, middlewares, Swagger y configuración de `Program.cs`.

#### La Regla de Oro (Regla de Dependencia):
> **Las dependencias de código fuente solo pueden apuntar HACIA ADENTRO.**  
> El Dominio no sabe que existe la Base de Datos. La Aplicación no sabe qué controlador HTTP la está llamando.

---

## PARTE 2: LO QUE TE SIRVE PARA CONSTRUIR EL E-COMMERCE

### 1. Estructura de Proyectos en .NET 10
Para construir el e-commerce creamos una solución con 3 bibliotecas de clases (`Class Library`) y 1 proyecto `Web API`:

```text
ECommerce/
├── ECommerce.slnx                  (Formato de solución moderno por defecto en .NET 10)
└── src/
    ├── ECommerce.Domain/           (Class Library - net10.0)
    ├── ECommerce.Application/      (Class Library - net10.0)
    ├── ECommerce.Infrastructure/   (Class Library - net10.0)
    └── ECommerce.WebApi/           (Web API - ASP.NET Core net10.0)
```

### 2. Matriz de Referencias Permitidas

| Proyecto | Depende de... | ¿Por qué? |
| :--- | :--- | :--- |
| **`ECommerce.Domain`** | *Ninguno* (0 referencias) | Es independiente de frameworks y bases de datos. |
| **`ECommerce.Application`** | `ECommerce.Domain` | Conoce las entidades para orquestar los casos de uso. |
| **`ECommerce.Infrastructure`**| `ECommerce.Application`, `ECommerce.Domain` | Implementa las interfaces de repositorio con EF Core 10. |
| **`ECommerce.WebApi`** | `ECommerce.Application`, `ECommerce.Infrastructure` | Ensambla las dependencias en `Program.cs` y expone la API. |

⚠️ **Error fatal común:** Si agregás una referencia desde `Domain` hacia `Infrastructure` o hacia `WebApi`, rompiste Clean Architecture inmediatamente.

---

### 3. Comandos CLI para Crear la Estructura en PowerShell (.NET 10)

Ejecutá estos comandos en tu terminal PowerShell posicionada en la raíz del proyecto para crear la solución y los 4 proyectos apuntando automáticamente a `net10.0`:

```powershell
# 1. Verificar que tenés el SDK de .NET 10 activo
dotnet --version

# 2. Crear la solución en la raíz (en .NET 10 crea ECommerce.slnx por defecto; si preferís el formato clásico usá: dotnet new sln -n ECommerce -f sln)
dotnet new sln -n ECommerce

# 3. Crear la carpeta src y los 4 proyectos
mkdir src
cd src
dotnet new classlib -n ECommerce.Domain
dotnet new classlib -n ECommerce.Application
dotnet new classlib -n ECommerce.Infrastructure
dotnet new webapi -n ECommerce.WebApi --use-controllers
cd ..

# 4. Agregar los proyectos a la solución
dotnet sln add src/ECommerce.Domain/ECommerce.Domain.csproj
dotnet sln add src/ECommerce.Application/ECommerce.Application.csproj
dotnet sln add src/ECommerce.Infrastructure/ECommerce.Infrastructure.csproj
dotnet sln add src/ECommerce.WebApi/ECommerce.WebApi.csproj

# 5. Establecer las referencias estrictas de Clean Architecture
dotnet add src/ECommerce.Application reference src/ECommerce.Domain
dotnet add src/ECommerce.Infrastructure reference src/ECommerce.Application
dotnet add src/ECommerce.WebApi reference src/ECommerce.Application
dotnet add src/ECommerce.WebApi reference src/ECommerce.Infrastructure

# 6. Borrar los archivos vacíos Class1.cs que crea la plantilla por defecto
Remove-Item src/ECommerce.Domain/Class1.cs, src/ECommerce.Application/Class1.cs, src/ECommerce.Infrastructure/Class1.cs -Force

# 7. Verificar que la solución compila limpia
dotnet build
```

> 💡 **Resultado de este paso:** Se habrán creado las 4 carpetas de proyectos dentro de `src/` compilando en `.NET 10`. En las siguientes unidades (del `02` al `07`) iremos creando los archivos `.cs` dentro de cada proyecto siguiendo las rutas indicadas.
