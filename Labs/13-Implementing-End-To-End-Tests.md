# Lab 13 – Implementing End-to-End Tests

## 1. Context

End-to-end tests prove the integrated platform still returns `ORD-1001` after a change. The test host starts the API and calls the HTTP endpoints.

## 2. Goal

Create `PlatformApi` and `PlatformApi.E2E`.

The tests must pass for health, order total `32.08`, and RAG citation `DOC-1`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the projects

```powershell
mkdir C:\LearnPath\Module19\Lab13
cd C:\LearnPath\Module19\Lab13
dotnet new sln -n PlatformE2E
dotnet new web -n PlatformApi -f net10.0
dotnet new xunit -n PlatformApi.E2E -f net10.0
dotnet sln add PlatformApi PlatformApi.E2E
dotnet add PlatformApi.E2E reference PlatformApi
dotnet add PlatformApi.E2E package Microsoft.AspNetCore.Mvc.Testing --version 10.0.16
Remove-Item .\PlatformApi.E2E\UnitTest1.cs
```

### Step 2 – Replace PlatformApi\Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
app.MapGet("/health", () => Results.Ok(new { status = "Healthy" }));
app.MapGet("/api/orders/{orderId}", (string orderId) =>
    orderId == "ORD-1001"
        ? Results.Ok(new { orderId, total = 32.08m })
        : Results.NotFound());
app.MapPost("/api/rag/query", () => Results.Ok(new { answer = "32.08", citation = "DOC-1" }));
app.Run();

public partial class Program;
```

### Step 3 – Create PlatformApi.E2E\PlatformE2ETests.cs

```csharp
using System.Net;
using Microsoft.AspNetCore.Mvc.Testing;

namespace PlatformApi.E2E;

public class PlatformE2ETests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public PlatformE2ETests(WebApplicationFactory<Program> factory) => _client = factory.CreateClient();

    [Fact]
    public async Task Health_ReturnsHealthy()
    {
        HttpResponseMessage response = await _client.GetAsync("/health");
        string body = await response.Content.ReadAsStringAsync();
        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
        Assert.Contains("Healthy", body);
    }

    [Fact]
    public async Task Order_ReturnsTotal()
    {
        string body = await _client.GetStringAsync("/api/orders/ORD-1001");
        Assert.Contains("32.08", body);
    }

    [Fact]
    public async Task Rag_ReturnsCitation()
    {
        HttpResponseMessage response = await _client.PostAsync("/api/rag/query", new StringContent("{}"));
        string body = await response.Content.ReadAsStringAsync();
        Assert.Contains("DOC-1", body);
        Assert.Contains("32.08", body);
    }
}
```

## 5. Execution

```powershell
dotnet test
```

## 6. Expected Output

Three tests pass.

## 7. Verification

1. Confirm the health test passes.
2. Confirm the order test sees `32.08`.
3. Confirm the RAG test sees `DOC-1`.
