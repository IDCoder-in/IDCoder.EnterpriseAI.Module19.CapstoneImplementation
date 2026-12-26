# Lab 04 – Implementing Document Management and Ingestion

## 1. Context

Support answers come from packing notes. The platform accepts a document upload and stores the text for later retrieval.

## 2. Goal

Create a .NET 10 Web API named `PlatformApi`.

`POST /api/documents` must store a packing note. `GET /api/documents/DOC-1` must return text that contains `ORD-1001` and `32.08`.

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
mkdir C:\LearnPath\Module19\Lab04
cd C:\LearnPath\Module19\Lab04
dotnet new webapi -n PlatformApi -f net10.0
cd PlatformApi
```

### Step 2 – Replace Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
var documents = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase);

app.MapPost("/api/documents", (DocumentUpload upload) =>
{
    documents[upload.DocumentId] = upload.Text;
    return Results.Created($"/api/documents/{upload.DocumentId}", upload);
});

app.MapGet("/api/documents/{documentId}", (string documentId) =>
    documents.TryGetValue(documentId, out string? text)
        ? Results.Ok(new { documentId, text })
        : Results.NotFound());

app.Run();

public sealed record DocumentUpload(string DocumentId, string Text);
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5804
```

```powershell
Set-Content -Path .\doc.json -Value '{"documentId":"DOC-1","text":"ORD-1001 Northwind Retail packing note. Total 32.08."}' -Encoding ascii
curl.exe -X POST http://localhost:5804/api/documents -H "Content-Type: application/json" --data-binary "@doc.json"
curl.exe http://localhost:5804/api/documents/DOC-1
```

## 6. Expected Output

The GET response contains `DOC-1`, `ORD-1001`, and `32.08`.

## 7. Verification

1. Confirm the POST creates `DOC-1`.
2. Confirm the GET returns the packing note.
3. Confirm the text contains `32.08`.
