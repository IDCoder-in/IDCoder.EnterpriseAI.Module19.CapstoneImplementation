# Lab 02 – Implementing Authentication and Tenant Management

## 1. Context

The platform is multi-tenant. A user signs in and receives a token that carries the tenant. Later requests send that token. This lab issues a local lab token for Northwind Retail.

## 2. Goal

Create a .NET 10 Web API named `PlatformApi`.

`POST /api/auth/token` must return a token. `GET /api/tenants/current` with that token must return `northwind`.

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
mkdir C:\LearnPath\Module19\Lab02
cd C:\LearnPath\Module19\Lab02
dotnet new webapi -n PlatformApi -f net10.0 --use-controllers
cd PlatformApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\PlatformApi.http
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer --version 10.0.16
dotnet add package System.IdentityModel.Tokens.Jwt --version 8.19.2
dotnet add package Microsoft.Bcl.Cryptography --version 10.0.16
```

### Step 2 – Replace Program.cs

```csharp
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using System.Text;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.Authorization;
using Microsoft.IdentityModel.Tokens;

const string signingKey = "LearnPathLocalSigningKey-32bytes!!";
var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(signingKey));

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = false,
            ValidateAudience = false,
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = key
        };
    });
builder.Services.AddAuthorization();
var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();

app.MapPost("/api/auth/token", () =>
{
    var token = new JwtSecurityToken(
        claims:
        [
            new Claim(ClaimTypes.Name, "northwind-admin"),
            new Claim("tenantId", "northwind")
        ],
        expires: DateTime.UtcNow.AddHours(1),
        signingCredentials: new SigningCredentials(key, SecurityAlgorithms.HmacSha256));
    return Results.Ok(new { accessToken = new JwtSecurityTokenHandler().WriteToken(token) });
});

app.MapGet("/api/tenants/current", [Authorize] (ClaimsPrincipal user) =>
    Results.Ok(new { tenantId = user.FindFirst("tenantId")?.Value, name = "Northwind Retail" }));

app.Run();
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5802
```

```powershell
Set-Content -Path .\token.json -Value "{}" -Encoding ascii
curl.exe -s -X POST http://localhost:5802/api/auth/token --data-binary "@token.json" -H "Content-Type: application/json"
curl.exe -H "Authorization: Bearer <token>" http://localhost:5802/api/tenants/current
```

## 6. Expected Output

The token call returns `accessToken`. The tenant call returns:

```json
{"tenantId":"northwind","name":"Northwind Retail"}
```

## 7. Verification

1. Confirm a token is issued.
2. Confirm the current tenant is `northwind`.
3. Confirm an anonymous tenant call returns 401.
