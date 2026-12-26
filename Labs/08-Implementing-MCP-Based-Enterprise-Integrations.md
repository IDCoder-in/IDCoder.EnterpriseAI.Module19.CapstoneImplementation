# Lab 08 – Implementing MCP-Based Enterprise Integrations

## 1. Context

The platform exposes order tools through MCP. A client lists the tools and calls `get_order_total` for `ORD-1001`.

## 2. Goal

Create `PlatformMcpServer` and `PlatformMcpClient`.

When the server is running, the client must print total `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained. Use two terminals.

## 4. Step-by-Step Practice

### Step 1 – Create the server

```powershell
mkdir C:\LearnPath\Module19\Lab08
cd C:\LearnPath\Module19\Lab08
dotnet new web -n PlatformMcpServer -f net10.0
cd PlatformMcpServer
dotnet add package ModelContextProtocol.AspNetCore --version 2.5.0
```

Replace `Program.cs`:

```csharp
using System.ComponentModel;
using ModelContextProtocol.Server;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddMcpServer()
    .WithHttpTransport(options => options.Stateless = true)
    .WithToolsFromAssembly();
var app = builder.Build();
app.MapMcp();
app.Run();

[McpServerToolType]
public static class OrderTools
{
    [McpServerTool, Description("Return the total for a Northwind order.")]
    public static string GetOrderTotal(string orderId)
        => orderId == "ORD-1001" ? "32.08" : "0";
}
```

### Step 2 – Create the client

```powershell
cd C:\LearnPath\Module19\Lab08
dotnet new console -n PlatformMcpClient -f net10.0
cd PlatformMcpClient
dotnet add package ModelContextProtocol --version 2.5.0
```

Replace `Program.cs`:

```csharp
using ModelContextProtocol.Client;

var transport = new HttpClientTransport(new HttpClientTransportOptions
{
    Endpoint = new Uri("http://localhost:5808"),
    TransportMode = HttpTransportMode.StreamableHttp
});
await using var mcp = await McpClient.CreateAsync(transport);
var tools = await mcp.ListToolsAsync();
Console.WriteLine($"ToolCount: {tools.Count}");
var result = await mcp.CallToolAsync("get_order_total", new Dictionary<string, object?> { ["orderId"] = "ORD-1001" });
Console.WriteLine($"Total: {result.Content.FirstOrDefault()?.ToString()}");
```

If `CallToolAsync` needs a different argument shape for this SDK version, use the named-argument overload that the installed package supports.

## 5. Execution

```powershell
cd C:\LearnPath\Module19\Lab08\PlatformMcpServer
dotnet run --urls http://localhost:5808
```

```powershell
cd C:\LearnPath\Module19\Lab08\PlatformMcpClient
dotnet run
```

## 6. Expected Output

```text
ToolCount: 1
Total: 32.08
```

The total line may include extra MCP content formatting. It must contain `32.08`.

## 7. Verification

1. Confirm the client lists one tool.
2. Confirm the tool result contains `32.08`.
3. Confirm the server listens on port `5808`.
