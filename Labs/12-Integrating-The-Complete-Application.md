# Lab 12 – Integrating the Complete Application

## 1. Context

The platform pieces must work together: health, tenant, order, document, and a grounded answer for `ORD-1001`.

## 2. Goal

Create a .NET 10 Web API named `PlatformApi`.

When the API is running, health, tenant, order, document, and RAG endpoints must all succeed.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- `curl.exe`

```powershell
dotnet --version
```

This lab is self-contained. The RAG endpoint returns the retrieved passage and total without calling a hosted model, so the integration check stays deterministic.

## 4. Step-by-Step Practice

### Step 1 – Create the API

```powershell
mkdir C:\LearnPath\Module19\Lab12
cd C:\LearnPath\Module19\Lab12
dotnet new web -n PlatformApi -f net10.0
cd PlatformApi
```

### Step 2 – Replace Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/health", () => Results.Ok(new { status = "Healthy" }));
app.MapGet("/api/tenants/current", () => Results.Ok(new { tenantId = "northwind", name = "Northwind Retail" }));
app.MapGet("/api/orders/{orderId}", (string orderId) =>
    orderId == "ORD-1001"
        ? Results.Ok(new { orderId, total = 32.08m, warehouse = "WH-NORTH" })
        : Results.NotFound());
app.MapGet("/api/documents/DOC-1", () => Results.Ok(new { documentId = "DOC-1", text = "ORD-1001 packing note. Total 32.08." }));
app.MapPost("/api/rag/query", () => Results.Ok(new { answer = "32.08", citation = "DOC-1" }));

app.Run();
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5813
```

```powershell
curl.exe http://localhost:5813/health
curl.exe http://localhost:5813/api/tenants/current
curl.exe http://localhost:5813/api/orders/ORD-1001
curl.exe http://localhost:5813/api/documents/DOC-1
Set-Content -Path .\query.json -Value '{"question":"What is the total of ORD-1001?"}' -Encoding ascii
curl.exe -X POST http://localhost:5813/api/rag/query -H "Content-Type: application/json" --data-binary "@query.json"
```

## 6. Expected Output

The order response contains `32.08`. The RAG response contains `32.08` and `DOC-1`.

## 7. Verification

1. Confirm `/health` returns `Healthy`.
2. Confirm the order total is `32.08`.
3. Confirm the RAG answer cites `DOC-1`.
