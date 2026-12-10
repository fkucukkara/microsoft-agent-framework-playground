# Copilot Instructions

Console cheatsheet of Microsoft Agent Framework samples (.NET 10, C#, nullable enabled) against Microsoft Foundry.

## Layout
- `src/AgentFrameworkCheatsheet/Program.cs`: menu that dispatches to `Samples/StepNN_*.cs`.
- Each step is a self-contained `static` class with `RunAsync()`; register new steps in `Program.cs` menu and switch.
- `Configuration/AgentConfig.cs`: shared endpoint, deployment name, and client factories. Reuse it; don't duplicate client wiring.

## Conventions
- Authenticate with `AzureCliCredential` (`az login`); never hardcode keys or secrets.
- Read settings from environment variables (`AZURE_OPENAI_DEPLOYMENT_NAME`, `FOUNDRY_PROJECT_ENDPOINT`, `FOUNDRY_AGENT_NAME`) with sensible defaults.
- Add `using Azure.AI.Projects;` wherever `AsAIAgent(...)` is called, otherwise it resolves to the wrong overload.
- `OPENAI001` is suppressed in the csproj for the preview Responses client; keep new preview usage documented.
- Keep samples short and readable; comment only the non-obvious.

## Build and run
- `dotnet build AgentFrameworkCheatsheet.slnx`
- `dotnet run --project src/AgentFrameworkCheatsheet`
