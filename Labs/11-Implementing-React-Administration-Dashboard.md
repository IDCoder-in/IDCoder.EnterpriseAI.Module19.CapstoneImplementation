# Lab 11 – Implementing the React Administration Dashboard

## 1. Context

Tenant admins need a browser page that shows `ORD-1001`. A React dashboard calls the platform API and displays the total.

## 2. Goal

Create a .NET 10 Web API named `PlatformApi` and a React application named `admin-dashboard`.

When both are running, the dashboard must display `ORD-1001` and `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- Node.js LTS and npm
- PowerShell or another terminal

```powershell
dotnet --version
node --version
npm --version
```

This lab is self-contained. Use two terminals.

## 4. Step-by-Step Practice

### Step 1 – Create the API

```powershell
mkdir C:\LearnPath\Module19\Lab11
cd C:\LearnPath\Module19\Lab11
dotnet new webapi -n PlatformApi -f net10.0 --use-controllers
cd PlatformApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\PlatformApi.http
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
            ? Ok(new { orderId, customer = "Northwind Retail", total = 32.08m })
            : NotFound();
}
```

Replace `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddCors(options =>
{
    options.AddDefaultPolicy(policy => policy.AllowAnyOrigin().AllowAnyHeader().AllowAnyMethod());
});
var app = builder.Build();
app.UseCors();
app.MapControllers();
app.Run();
```

### Step 2 – Create the React application

```powershell
cd C:\LearnPath\Module19\Lab11
npm create vite@latest admin-dashboard -- --template react
cd admin-dashboard
npm install
```

Replace `src\App.jsx`:

```jsx
import { useEffect, useState } from "react";

export default function App() {
  const [order, setOrder] = useState(null);

  useEffect(() => {
    fetch("http://localhost:5811/api/orders/ORD-1001")
      .then((response) => response.json())
      .then(setOrder);
  }, []);

  if (!order) {
    return <p>Loading ORD-1001...</p>;
  }

  return (
    <main>
      <h1>Enterprise AI Operations Platform</h1>
      <p>Order: {order.orderId}</p>
      <p>Customer: {order.customer}</p>
      <p>Total: {order.total}</p>
    </main>
  );
}
```

## 5. Execution

```powershell
cd C:\LearnPath\Module19\Lab11\PlatformApi
dotnet run --urls http://localhost:5811
```

```powershell
cd C:\LearnPath\Module19\Lab11\admin-dashboard
npm run dev -- --host 127.0.0.1 --port 5812
```

Open `http://127.0.0.1:5812`.

## 6. Expected Output

The page shows:

```text
Order: ORD-1001
Customer: Northwind Retail
Total: 32.08
```

## 7. Verification

1. Confirm the API returns `32.08`.
2. Confirm the dashboard displays `ORD-1001`.
3. Confirm the dashboard displays `32.08`.
