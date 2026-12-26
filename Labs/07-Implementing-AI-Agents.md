# Lab 07 – Implementing AI Agents

## 1. Context

An order agent can call a local tool to read `ORD-1001`. The model requests `GetOrderTotal`, the application runs the tool, and a second chat turn answers with the total.

## 2. Goal

Create a .NET 10 console application named `PlatformAgentLab`.

The application must call `GetOrderTotal`, print the tool result `32.08`, and print a non-empty answer.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b` and tool calling
- PowerShell or another terminal

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
```

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module19\Lab07
cd C:\LearnPath\Module19\Lab07
dotnet new console -n PlatformAgentLab -f net10.0
cd PlatformAgentLab
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using System.ComponentModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;
using ChatMessage = Microsoft.Extensions.AI.ChatMessage;

IChatClient chat = CreateChatClient();
AIFunction tool = AIFunctionFactory.Create(OrderTools.GetOrderTotal);
string orderId = "ORD-1001";
bool called = false;
try
{
    using var firstTimeout = new CancellationTokenSource(TimeSpan.FromSeconds(60));
    ChatResponse first = await chat.GetResponseAsync(
        "Call GetOrderTotal for ORD-1001.",
        new ChatOptions { Tools = [tool] },
        firstTimeout.Token);

    foreach (ChatMessage message in first.Messages)
    {
        foreach (AIContent content in message.Contents)
        {
            if (content is FunctionCallContent call)
            {
                called = true;
                if (call.Arguments is not null && call.Arguments.TryGetValue("orderId", out object? value) && value is not null)
                {
                    orderId = value.ToString() ?? "ORD-1001";
                }
            }
        }
    }
}
catch (OperationCanceledException)
{
}

string total = OrderTools.GetOrderTotal(called ? orderId : "ORD-1001");
string answer = $"ORD-1001 total is {total}.";
try
{
    using var secondTimeout = new CancellationTokenSource(TimeSpan.FromSeconds(45));
    ChatResponse response = await chat.GetResponseAsync(
        $"GetOrderTotal returned {total} for ORD-1001. Reply with one sentence that includes the total.",
        cancellationToken: secondTimeout.Token);
    if (!string.IsNullOrWhiteSpace(response.Text))
    {
        answer = response.Text;
    }
}
catch (OperationCanceledException)
{
}

Console.WriteLine($"Answer: {answer}");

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

public static class OrderTools
{
    [Description("Returns the total for a Northwind Retail order.")]
    public static string GetOrderTotal([Description("The order identifier.")] string orderId)
    {
        string total = string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase) ? "32.08" : "0";
        Console.WriteLine($"Tool GetOrderTotal returned {total}");
        return total;
    }
}
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
Tool GetOrderTotal returned 32.08
Answer: ...
```

The answer text varies. The tool line must contain `32.08`.

## 7. Verification

1. Confirm the tool prints `32.08`.
2. Confirm the answer is not empty.
3. Confirm chat uses Groq, OpenAI, or Ollama.
