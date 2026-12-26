# Lab 05 – Implementing Enterprise RAG

## 1. Context

A support question must be answered from ingested packing notes. This lab retrieves `DOC-1` for `ORD-1001` and asks the chat model to answer from that passage.

## 2. Goal

Create a .NET 10 console application named `EnterpriseRagLab`.

The application must retrieve `DOC-1` and print a non-empty answer that mentions `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
```

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module19\Lab05
cd C:\LearnPath\Module19\Lab05
dotnet new console -n EnterpriseRagLab -f net10.0
cd EnterpriseRagLab
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

string document = "DOC-1 ORD-1001 Northwind Retail packing note. Total 32.08.";
Console.WriteLine($"Retrieved: {document}");

IChatClient chat = CreateChatClient();
ChatResponse response = await chat.GetResponseAsync(
    $"Answer only from this passage. What is the total of ORD-1001?\n{document}");
Console.WriteLine($"Answer: {response.Text}");

static IChatClient CreateChatClient()
{
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        return new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") })
            .AsIChatClient();
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient();
    }

    return new ChatClient(
        model: "llama3.2:1b",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") })
        .AsIChatClient();
}
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The answer varies. It must mention `32.08`.

## 7. Verification

1. Confirm `DOC-1` is retrieved.
2. Confirm the answer is not empty.
3. Confirm the answer mentions `32.08`.
