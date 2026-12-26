# Lab 06 – Implementing Multi-Provider AI Integration

## 1. Context

The platform selects Groq, then OpenAI, then Ollama. This lab prints the selected provider and asks for the `ORD-1001` total.

## 2. Goal

Create a .NET 10 console application named `MultiProviderLab`.

The application must print the selected provider and a non-empty reply.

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
mkdir C:\LearnPath\Module19\Lab06
cd C:\LearnPath\Module19\Lab06
dotnet new console -n MultiProviderLab -f net10.0
cd MultiProviderLab
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

string provider = SelectProvider();
Console.WriteLine($"Provider: {provider}");
IChatClient chat = CreateChatClient();
ChatResponse response = await chat.GetResponseAsync("Reply with one sentence: ORD-1001 total is 32.08.");
Console.WriteLine($"Reply: {response.Text}");

static string SelectProvider()
{
    if (!string.IsNullOrWhiteSpace(Environment.GetEnvironmentVariable("GROQ_API_KEY"))) return "Groq";
    if (!string.IsNullOrWhiteSpace(Environment.GetEnvironmentVariable("OPENAI_API_KEY"))) return "OpenAI";
    return "Ollama";
}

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

`Provider` is `Groq`, `OpenAI`, or `Ollama`. The reply is not empty.

## 7. Verification

1. Confirm the provider name is printed.
2. Confirm the reply is not empty.
3. Confirm the prompt mentions `ORD-1001`.
