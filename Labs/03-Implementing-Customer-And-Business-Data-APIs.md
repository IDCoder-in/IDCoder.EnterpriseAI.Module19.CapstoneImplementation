# Lab 03 – Implementing Customer and Business Data APIs

## 1. Context

The platform exposes customer and order APIs. Northwind Retail can read `ORD-1001` and the catalog prices for `SKU-TEA` and `SKU-MUG`.

## 2. Goal

Create a .NET 10 Web API named `PlatformApi`.

When the API is running:

- `GET /api/customers/CUST-01` returns `Northwind Retail`
- `GET /api/orders/ORD-1001` returns `32.08`
- `GET /api/products/SKU-TEA` returns `12.50`

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- `curl.exe`

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the API

```powershell
mkdir C:\LearnPath\Module19\Lab03
cd C:\LearnPath\Module19\Lab03
dotnet new webapi -n PlatformApi -f net10.0 --use-controllers
cd PlatformApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\PlatformApi.http
```

### Step 2 – Create the controllers

Create `Controllers\CustomersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace PlatformApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class CustomersController : ControllerBase
{
    [HttpGet("{customerId}")]
    public IActionResult GetById(string customerId) =>
        customerId == "CUST-01"
            ? Ok(new { customerId, name = "Northwind Retail", tenantId = "northwind" })
            : NotFound();
}
```

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace PlatformApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    [HttpGet("{orderId}")]
    public IActionResult GetById(string orderId) =>
        orderId == "ORD-1001"
            ? Ok(new { orderId, customerId = "CUST-01", total = 32.08m })
            : NotFound();
}
```

Create `Controllers\ProductsController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace PlatformApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet("{sku}")]
    public IActionResult GetBySku(string sku) => sku switch
    {
        "SKU-TEA" => Ok(new { sku, price = 12.50m }),
        "SKU-MUG" => Ok(new { sku, price = 7.08m }),
        _ => NotFound()
    };
}
```

### Step 3 – Replace Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5803
```

```powershell
curl.exe http://localhost:5803/api/customers/CUST-01
curl.exe http://localhost:5803/api/orders/ORD-1001
curl.exe http://localhost:5803/api/products/SKU-TEA
curl.exe http://localhost:5803/api/products/SKU-MUG
```

## 6. Expected Output

The order response contains `32.08`. The tea response contains `12.50`. The mug response contains `7.08`.

## 7. Verification

1. Confirm the customer is `Northwind Retail`.
2. Confirm the order total is `32.08`.
3. Confirm both product prices.
