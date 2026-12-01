# 07. Seguridad: Autenticación, JWT y Control de Acceso (RBAC)

> **Capa:** Seguridad e Infraestructura (`ECommerce.Infrastructure` / `ECommerce.WebApi` · `.NET 10`)  
> **Dependencias:** `System.IdentityModel.Tokens.Jwt`, `Microsoft.AspNetCore.Authentication.JwtBearer`, `BCrypt.Net-Next`.  
> **Objetivo:** Implementar autenticación stateless con JWT en .NET 10, hasheo adaptativo de contraseñas con BCrypt, manejo seguro de secretos con `user-secrets` y autorización basada en roles (RBAC) y pertenencia.

---

## PARTE 1: DEFINICIONES ESENCIALES (Teoría para Exámenes)

### 1. Autenticación vs Autorización
* **Autenticación (401 Unauthorized):** Responde a: *¿Quién sos?*  
  Verifica las credenciales del usuario (email/contraseña o firma del token JWT).
* **Autorización (403 Forbidden):** Responde a: *¿Tenés permiso para realizar esta acción?*  
  Comprueba si el usuario autenticado tiene el rol o permisos necesarios (ej: solo `Admin` puede crear productos).

### 2. Arquitectura Stateless (Sin Estado)
* El protocolo HTTP es *stateless* por diseño.
* **Modelo Stateful (Sesiones en Servidor):** Guarda una sesión en la memoria RAM del servidor. *Desventaja:* No escala horizontalmente; requiere sesiones pegajosas (*sticky sessions*).
* **Modelo Stateless (JWT):** El servidor **no guarda estado en memoria**. Toda la información de identidad viaja firmada criptográficamente dentro del token que envía el cliente en la cabecera `Authorization: Bearer <token>`.

### 3. Estructura de un JWT (RFC 7519)
Un token JWT tiene 3 partes separadas por puntos (`header.payload.signature`):
1. **Header:** Algoritmo de firma (`HS256`) y tipo (`JWT`).
2. **Payload:** Contiene los **Claims** (afirmaciones del usuario: `nameid`, `email`, `role`, `exp`).  
   ⚠️ *Nota importante:* El payload está en Base64Url y cualquiera puede leerlo. **Nunca** guardar contraseñas ni datos sensibles dentro de un JWT.
3. **Signature:** Hash criptográfico generado con `Header + Payload + SecretKey`. Garantiza que el token no haya sido adulterado.

### 4. Hashing de Contraseñas con Salt y Algoritmos Adaptativos
* **¿Por qué jamás usar texto plano ni MD5/SHA-256 plano?**  
  Son algoritmos ultrarrápidos diseñados para verificar integridad de archivos. Un atacante puede probar miles de millones de combinaciones por segundo usando *Rainbow Tables*.
* **Solución (BCrypt / PBKDF2):**  
  * **Salt automático:** Cadena aleatoria única por usuario. Si dos usuarios tienen la misma contraseña, sus hashes son completamente diferentes.
  * **Factor de costo (Work Factor):** Diseñado deliberadamente para tardar 100-300 ms por cálculo, haciendo inviable un ataque por fuerza bruta.

---

## PARTE 2: PAQUETES NUGET Y SECRETOS EN POWERSHELL (.NET 10)

### 1. Instalar paquetes de seguridad en `ECommerce.Infrastructure`
```powershell
dotnet add src/ECommerce.Infrastructure package BCrypt.Net-Next
dotnet add src/ECommerce.Infrastructure package System.IdentityModel.Tokens.Jwt
```

### 2. Configurar `User Secrets` en Desarrollo Local
Nunca guardes la clave del JWT en texto plano dentro de `appsettings.json` al subir código a GitHub:

```powershell
cd src/ECommerce.WebApi

# Inicializar secretos locales para desarrollo
dotnet user-secrets init

# Guardar la clave privada de firma (debe tener al menos 32 caracteres / 256 bits)
dotnet user-secrets set "Jwt:Key" "EstaEsUnaClaveSuperSecretaParaFirmarJWTDeECommerce2026!"
dotnet user-secrets set "Jwt:Issuer" "ECommerceApi"
dotnet user-secrets set "Jwt:Audience" "ECommerceFrontend"

cd ../..
```

**Para producción en servidor / contenedor:**
```powershell
$env:JWT__KEY = "EstaEsUnaClaveSuperSecretaParaFirmarJWTDeECommerce2026!"
$env:JWT__ISSUER = "ECommerceApi"
$env:JWT__AUDIENCE = "ECommerceFrontend"
```

---

## PARTE 3: MAPA DE ARCHIVOS A CREAR EN EL PROYECTO

```text
src/
├── ECommerce.Infrastructure/
│   ├── DependencyInjection.cs                      👈 Registrar IPasswordHasher y TokenService
│   └── Security/
│       ├── PasswordHasher.cs                       👈 Archivo 1: Hasheo BCrypt
│       └── TokenService.cs                         👈 Archivo 2: Generador de JWT
└── ECommerce.WebApi/
    └── Controllers/
        └── OrdersController.cs                     👈 Archivo 3: Validación de pertenencia (ya integrado en Unidad 06)
```

---

## PARTE 4: CÓDIGO C# CON RUTA EXACTA DE CADA ARCHIVO

### 1. Hasheador de Contraseñas con BCrypt
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Infrastructure/Security/PasswordHasher.cs`
* **Propósito:** Genera hashes con salt y verifica credenciales de login de forma segura.

```csharp
namespace ECommerce.Infrastructure.Security;

public interface IPasswordHasher
{
    string HashPassword(string plainPassword);
    bool VerifyPassword(string plainPassword, string passwordHash);
}

public class PasswordHasher : IPasswordHasher
{
    public string HashPassword(string plainPassword) =>
        BCrypt.Net.BCrypt.HashPassword(plainPassword, workFactor: 12);

    public bool VerifyPassword(string plainPassword, string passwordHash) =>
        BCrypt.Net.BCrypt.Verify(plainPassword, passwordHash);
}
```

---

### 2. Generador de Tokens JWT
* **Acción:** Crear archivo nuevo.
* **Ruta exacta:** `src/ECommerce.Infrastructure/Security/TokenService.cs`
* **Propósito:** Crea el token JWT firmado con los claims (`nameid`, `email`, `role`) para que el cliente lo use en sus peticiones.

```csharp
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using System.Text;
using Microsoft.Extensions.Configuration;
using Microsoft.IdentityModel.Tokens;

namespace ECommerce.Infrastructure.Security;

public class TokenService
{
    private readonly IConfiguration _config;

    public TokenService(IConfiguration config)
    {
        _config = config;
    }

    public string CreateToken(Guid userId, string email, string role)
    {
        var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_config["Jwt:Key"]!));
        var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

        var claims = new[]
        {
            new Claim(ClaimTypes.NameIdentifier, userId.ToString()),
            new Claim(ClaimTypes.Email, email),
            new Claim(ClaimTypes.Role, role), // "Admin" o "Customer"
            new Claim(JwtRegisteredClaimNames.Jti, Guid.NewGuid().ToString())
        };

        var tokenDescriptor = new SecurityTokenDescriptor
        {
            Subject = new ClaimsIdentity(claims),
            Expires = DateTime.UtcNow.AddHours(4),
            Issuer = _config["Jwt:Issuer"],
            Audience = _config["Jwt:Audience"],
            SigningCredentials = creds
        };

        var tokenHandler = new JwtSecurityTokenHandler();
        var token = tokenHandler.CreateToken(tokenDescriptor);

        return tokenHandler.WriteToken(token);
    }
}
```

---

### 3. Registrar los Servicios de Seguridad en DI
* **Acción:** Agregar estas dos líneas dentro de `AddInfrastructureServices` en `src/ECommerce.Infrastructure/DependencyInjection.cs` (con `using ECommerce.Infrastructure.Security;`).

```csharp
services.AddSingleton<IPasswordHasher, PasswordHasher>();
services.AddSingleton<TokenService>();
```

---

### 4. Validación de Pertenencia (Ownership Check)
* **Ubicación:** Ya integrado en el endpoint `GET /api/orders/{id}` dentro de `src/ECommerce.WebApi/Controllers/OrdersController.cs` (Unidad 06).
* **Regla:** Un usuario con rol `Customer` **solo puede consultar sus propias órdenes**; si intenta consultar un `id` que pertenece a otro usuario, la API responde `403 Forbidden`:

```csharp
var currentUserId = Guid.Parse(User.FindFirst(ClaimTypes.NameIdentifier)!.Value);
var isAdmin = User.IsInRole("Admin");

if (!isAdmin && order.UserId != currentUserId)
{
    return Forbid(); // 403 Forbidden
}
```
