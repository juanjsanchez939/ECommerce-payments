# 02. Capa de Dominio: Modelado y Reglas de Negocio E-Commerce

> **Capa:** Dominio (`ECommerce.Domain`)  
> **Dependencias:** Ninguna (C# 14 puro / .NET 10 BCL). No usa Entity Framework ni paquetes NuGet externos.  
> **Objetivo:** Definir las entidades centrales, objetos de valor, máquinas de estado y reglas invariantes del E-Commerce.

---

## PARTE 1: DEFINICIONES ESENCIALES (Teoría para Exámenes)

### 1. ¿Qué es la Capa de Dominio?
* Es el **corazón del software**. Contiene los conceptos del negocio, las reglas que rigen cómo opera la empresa y el estado de la información.
* **Regla de Oro:** Tiene **CERO dependencias** hacia el exterior. No debe referenciar a Entity Framework, ni ASP.NET Core, ni librerías de serialización JSON o bases de datos. Si la tecnología cambia, el dominio permanece intacto.

### 2. Entidad vs Objeto de Valor (Value Object)
Concepto central de Eric Evans (*Domain-Driven Design*):

| Característica | Entidad (`Entity`) | Objeto de Valor (`Value Object`) |
| :--- | :--- | :--- |
| **Identidad** | Posee un identificador único global (`Id: Guid` o `int`). | **No tiene identidad**. Se define por la combinación de sus atributos. |
| **Igualdad** | Dos entidades son iguales si sus `Id` son iguales, aunque sus propiedades difieran. | Dos objetos son iguales si todos sus valores internos son idénticos. |
| **Mutabilidad** | Su estado puede cambiar a lo largo del tiempo. | Es **inmutable** por definición. Si cambia un dato, se crea una nueva instancia. |
| **Ejemplo E-Commerce** | `Product`, `Order`, `Cart`, `User`. | `Address` (calle, ciudad, cp), `Money` (monto, moneda). |

### 3. Modelo Anémico vs Modelo Rico
* **Modelo Anémico (Anti-patrón):** Clases con solo propiedades públicas `get; set;` y sin comportamiento. La lógica de validación termina dispersa en controladores o servicios.
* **Modelo Rico (Buenas Prácticas):**
  * Propiedades con modificadores privados (`private set`).
  * El estado solo se modifica a través de **métodos explícitos de negocio** (`ReduceStock()`, `AddOrUpdateItem()`, `MarkAsPaid()`).
  * La entidad se auto-protege garantizando que nunca quede en un estado inválido (*invariante de negocio*).

---

## PARTE 2: MAPA DE ARCHIVOS A CREAR EN EL PROYECTO

Dentro del proyecto `src/ECommerce.Domain/`, vas a crear las siguientes carpetas y archivos:

```text
src/
└── ECommerce.Domain/
    ├── Enums/
    │   └── OrderStatus.cs             👈 Archivo 1: Estados del pedido
    ├── ValueObjects/
    │   └── Address.cs                 👈 Archivo 2: Dirección inmutable
    ├── Exceptions/
    │   └── DomainExceptions.cs        👈 Archivo 3: Excepciones de negocio
    └── Entities/
        ├── Product.cs                 👈 Archivo 4: Catálogo y stock
        ├── Cart.cs                    👈 Archivo 5: Carrito y sus ítems
        └── Order.cs                   👈 Archivo 6: Orden y sus ítems
```

---

## PARTE 3: CÓDIGO C# CON RUTA EXACTA DE CADA ARCHIVO

### 1. Estado de la Orden
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Domain/Enums/OrderStatus.cs`
* **Propósito:** Define los estados del ciclo de vida de un pedido en la tienda.

```csharp
namespace ECommerce.Domain.Enums;

public enum OrderStatus
{
    PendingPayment = 1,
    Paid = 2,
    Processing = 3,
    Shipped = 4,
    Delivered = 5,
    Cancelled = 6
}
```

---

### 2. Value Object: Dirección de Envío
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Domain/ValueObjects/Address.cs`
* **Propósito:** Objeto inmutable que almacena la dirección de entrega de una compra.

```csharp
namespace ECommerce.Domain.ValueObjects;

public record Address(
    string Street,
    string City,
    string State,
    string PostalCode,
    string Country
);
```

---

### 3. Excepciones del Dominio
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Domain/Exceptions/DomainExceptions.cs`
* **Propósito:** Excepciones que se disparan cuando se viola una regla del negocio (ej. comprar sin stock).

```csharp
namespace ECommerce.Domain.Exceptions;

public abstract class DomainException : Exception
{
    protected DomainException(string message) : base(message) { }
}

public class InsufficientStockException : DomainException
{
    public InsufficientStockException(string productName, int currentStock, int requested)
        : base($"Stock insuficiente para '{productName}'. Disponible: {currentStock}, Solicitado: {requested}.") { }
}

public class EmptyCartException : DomainException
{
    public EmptyCartException() : base("No se puede generar un pedido desde un carrito vacío.") { }
}

public class InvalidOrderStateTransitionException : DomainException
{
    public InvalidOrderStateTransitionException(string message) : base(message) { }
}
```

---

### 4. Entidad Producto
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Domain/Entities/Product.cs`
* **Propósito:** Representa un artículo en venta, protege el stock con métodos y posee token de concurrencia.

```csharp
using ECommerce.Domain.Exceptions;

namespace ECommerce.Domain.Entities;

public class Product
{
    public Guid Id { get; private set; }
    public string Name { get; private set; } = null!;
    public string Description { get; private set; } = null!;
    public decimal Price { get; private set; }
    public int Stock { get; private set; }
    public Guid CategoryId { get; private set; }
    public bool IsActive { get; private set; }
    public byte[] RowVersion { get; private set; } = []; // Concurrencia optimista

    private Product() { }

    public Product(string name, string description, decimal price, int initialStock, Guid categoryId)
    {
        if (string.IsNullOrWhiteSpace(name)) throw new ArgumentException("El nombre es obligatorio.");
        if (price <= 0) throw new ArgumentException("El precio debe ser mayor a 0.");
        if (initialStock < 0) throw new ArgumentException("El stock inicial no puede ser negativo.");

        Id = Guid.NewGuid();
        Name = name;
        Description = description;
        Price = price;
        Stock = initialStock;
        CategoryId = categoryId;
        IsActive = true;
    }

    public void ReduceStock(int quantity)
    {
        if (quantity <= 0) throw new ArgumentException("La cantidad debe ser mayor a 0.");
        if (Stock < quantity) throw new InsufficientStockException(Name, Stock, quantity);
        Stock -= quantity;
    }

    public void Restock(int quantity)
    {
        if (quantity <= 0) throw new ArgumentException("La cantidad debe ser positiva.");
        Stock += quantity;
    }

    public void UpdatePrice(decimal newPrice)
    {
        if (newPrice <= 0) throw new ArgumentException("El precio debe ser mayor a 0.");
        Price = newPrice;
    }
}
```

---

### 5. Carrito de Compras y CartItem
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Domain/Entities/Cart.cs`
* **Propósito:** Contiene la lógica del carrito de un usuario (`Cart`) y sus renglones (`CartItem`).

```csharp
namespace ECommerce.Domain.Entities;

public class Cart
{
    public Guid Id { get; private set; }
    public Guid UserId { get; private set; }
    private readonly List<CartItem> _items = new();
    public IReadOnlyCollection<CartItem> Items => _items.AsReadOnly();
    public DateTime LastModified { get; private set; }

    private Cart() { }

    public Cart(Guid userId)
    {
        Id = Guid.NewGuid();
        UserId = userId;
        LastModified = DateTime.UtcNow;
    }

    public void AddOrUpdateItem(Guid productId, string productName, decimal unitPrice, int quantity)
    {
        if (quantity <= 0) throw new ArgumentException("La cantidad debe ser mayor a 0.");

        var existingItem = _items.FirstOrDefault(i => i.ProductId == productId);
        if (existingItem != null)
        {
            existingItem.IncreaseQuantity(quantity);
        }
        else
        {
            _items.Add(new CartItem(Id, productId, productName, unitPrice, quantity));
        }

        LastModified = DateTime.UtcNow;
    }

    public void RemoveItem(Guid productId)
    {
        var item = _items.FirstOrDefault(i => i.ProductId == productId);
        if (item != null)
        {
            _items.Remove(item);
            LastModified = DateTime.UtcNow;
        }
    }

    public void Clear()
    {
        _items.Clear();
        LastModified = DateTime.UtcNow;
    }

    public decimal GetTotal() => _items.Sum(i => i.UnitPrice * i.Quantity);
}

public class CartItem
{
    public Guid Id { get; private set; }
    public Guid CartId { get; private set; }
    public Guid ProductId { get; private set; }
    public string ProductName { get; private set; } = null!;
    public decimal UnitPrice { get; private set; }
    public int Quantity { get; private set; }

    private CartItem() { }

    internal CartItem(Guid cartId, Guid productId, string productName, decimal unitPrice, int quantity)
    {
        Id = Guid.NewGuid();
        CartId = cartId;
        ProductId = productId;
        ProductName = productName;
        UnitPrice = unitPrice;
        Quantity = quantity;
    }

    internal void IncreaseQuantity(int amount) => Quantity += amount;
}
```

---

### 6. Orden de Compra y OrderItem
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Domain/Entities/Order.cs`
* **Propósito:** Representa la orden confirmada (`Order`), sus ítems (`OrderItem`) y controla transiciones de estado (*PendingPayment, Paid, Cancelled*).

```csharp
using ECommerce.Domain.Enums;
using ECommerce.Domain.Exceptions;
using ECommerce.Domain.ValueObjects;

namespace ECommerce.Domain.Entities;

public class Order
{
    public Guid Id { get; private set; }
    public Guid UserId { get; private set; }
    public OrderStatus Status { get; private set; }
    public Address ShippingAddress { get; private set; } = null!;
    public DateTime CreatedAt { get; private set; }
    public decimal TotalAmount { get; private set; }
    
    private readonly List<OrderItem> _items = new();
    public IReadOnlyCollection<OrderItem> Items => _items.AsReadOnly();

    private Order() { }

    public static Order Create(Guid userId, Address shippingAddress, IEnumerable<OrderItem> items)
    {
        var list = items.ToList();
        if (!list.Any()) throw new EmptyCartException();

        var order = new Order
        {
            Id = Guid.NewGuid(),
            UserId = userId,
            ShippingAddress = shippingAddress,
            Status = OrderStatus.PendingPayment,
            CreatedAt = DateTime.UtcNow
        };

        order._items.AddRange(list);
        order.TotalAmount = order._items.Sum(i => i.UnitPrice * i.Quantity);

        return order;
    }

    public void MarkAsPaid()
    {
        if (Status != OrderStatus.PendingPayment)
            throw new InvalidOrderStateTransitionException($"No se puede pagar una orden en estado '{Status}'.");

        Status = OrderStatus.Paid;
    }

    public void Cancel()
    {
        if (Status == OrderStatus.Shipped || Status == OrderStatus.Delivered)
            throw new InvalidOrderStateTransitionException("No se puede cancelar una orden ya despachada o entregada.");

        Status = OrderStatus.Cancelled;
    }
}

public class OrderItem
{
    public Guid Id { get; private set; }
    public Guid OrderId { get; private set; }
    public Guid ProductId { get; private set; }
    public string ProductName { get; private set; } = null!;
    public decimal UnitPrice { get; private set; }
    public int Quantity { get; private set; }

    private OrderItem() { }

    public OrderItem(Guid productId, string productName, decimal unitPrice, int quantity)
    {
        Id = Guid.NewGuid();
        ProductId = productId;
        ProductName = productName;
        UnitPrice = unitPrice;
        Quantity = quantity;
    }
}
```
