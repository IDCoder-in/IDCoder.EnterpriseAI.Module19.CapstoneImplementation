# Lab 10 – Implementing Approval and Audit Workflows

## 1. Context

A refund for `ORD-1001` must wait for an approver. Every decision is written to an audit log.

## 2. Goal

Create a .NET 10 console application named `ApprovalAuditLab`.

The application must print a pending refund, an approval, and an audit line that contains `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module19\Lab10
cd C:\LearnPath\Module19\Lab10
dotnet new console -n ApprovalAuditLab -f net10.0
cd ApprovalAuditLab
```

### Step 2 – Replace Program.cs

```csharp
var audit = new List<string>();

Console.WriteLine("Request: Refund ORD-1001 32.08");
audit.Add("Requested refund ORD-1001");

string decision = "Approved";
Console.WriteLine($"Decision: {decision}");
audit.Add($"{decision} refund ORD-1001");

Console.WriteLine("Result: Refund completed for ORD-1001 total 32.08");
audit.Add("Completed refund ORD-1001 32.08");

foreach (string entry in audit)
{
    Console.WriteLine($"Audit: {entry}");
}
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
Request: Refund ORD-1001 32.08
Decision: Approved
Result: Refund completed for ORD-1001 total 32.08
Audit: Requested refund ORD-1001
Audit: Approved refund ORD-1001
Audit: Completed refund ORD-1001 32.08
```

## 7. Verification

1. Confirm the refund is approved.
2. Confirm three audit lines are printed.
3. Confirm the result contains `32.08`.
