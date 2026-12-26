# Lab 01 – Creating the Enterprise AI Operations Platform Solution

## 1. Context

Module 18 designed the Enterprise AI Operations Platform. Implementation starts with a solution that can host the API and later labs. This lab creates the solution and a health endpoint.

## 2. Goal

Create a .NET 10 solution named `EnterpriseAI` with a Web API named `PlatformApi`.

When the API is running, `GET http://localhost:5801/health` must return `Healthy`, and `GET http://localhost:5801/api/orders/ORD-1001` must return `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- `curl.exe`

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the solution

```powershell
mkdir C:\LearnPath\Module19\Lab01
cd C:\LearnPath\Module19\Lab01
dotnet new sln -n EnterpriseAI
dotnet new webapi -n PlatformApi -f net10.0 --use-controllers
dotnet sln add PlatformApi
cd PlatformApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\PlatformApi.http
```

### Step 2 – Create Controllers\OrdersController.cs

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
            ? Ok(new { orderId, customer = "Northwind Retail", total = 32.08m })
            : NotFound();
}
```

### Step 3 – Replace Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.MapGet("/health", () => Results.Ok(new { status = "Healthy" }));
app.Run();
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5801
```

In a second terminal:

```powershell
curl.exe http://localhost:5801/health
curl.exe http://localhost:5801/api/orders/ORD-1001
```

## 6. Expected Output

```json
{"status":"Healthy"}
{"orderId":"ORD-1001","customer":"Northwind Retail","total":32.08}
```

## 7. Verification

1. Confirm `/health` returns `Healthy`.
2. Confirm `ORD-1001` returns `32.08`.
3. Confirm the solution contains `PlatformApi`.
