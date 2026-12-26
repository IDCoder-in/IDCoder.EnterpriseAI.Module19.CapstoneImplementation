# Lab 09 – Implementing Multi-Agent Business Workflows

## 1. Context

Order fulfilment uses billing and warehouse specialists in sequence. Billing reports `32.08`. Warehouse reports `WH-NORTH`.

## 2. Goal

Create a .NET 10 console application named `BusinessWorkflowLab`.

The application must print replies from `billing` and `warehouse`.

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
mkdir C:\LearnPath\Module19\Lab09
cd C:\LearnPath\Module19\Lab09
dotnet new console -n BusinessWorkflowLab -f net10.0
cd BusinessWorkflowLab
dotnet add package Microsoft.Agents.AI --version 1.29.0
dotnet add package Microsoft.Agents.AI.OpenAI --version 1.29.0
dotnet add package Microsoft.Agents.AI.Workflows --version 1.29.0
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.Workflows;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;
using ChatMessage = Microsoft.Extensions.AI.ChatMessage;

IChatClient chat = CreateChatClient();
AIAgent billing = chat.AsAIAgent("You are a Northwind billing clerk. Reply with ORD-1001 total 32.08.", name: "billing");
AIAgent warehouse = chat.AsAIAgent("You are a Northwind warehouse clerk. Confirm warehouse WH-NORTH for ORD-1001.", name: "warehouse");
Workflow workflow = AgentWorkflowBuilder.BuildSequential("fulfilment", billing, warehouse);

await using StreamingRun run = await InProcessExecution.RunStreamingAsync(
    workflow,
    new List<ChatMessage> { new(ChatRole.User, "Process Northwind order ORD-1001") });
await run.TrySendMessageAsync(new TurnToken(emitEvents: true));
await foreach (WorkflowEvent evt in run.WatchStreamAsync())
{
    if (evt is WorkflowOutputEvent output && output.Is(out List<ChatMessage>? messages))
    {
        foreach (ChatMessage message in messages)
        {
            Console.WriteLine($"{message.AuthorName}: {message.Text}");
        }
    }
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

The replies vary. The output must include `billing` and `warehouse`.

## 7. Verification

1. Confirm both agents produced output.
2. Confirm the conversation mentions `ORD-1001` or `32.08`.
3. Confirm chat uses Groq, OpenAI, or Ollama.
