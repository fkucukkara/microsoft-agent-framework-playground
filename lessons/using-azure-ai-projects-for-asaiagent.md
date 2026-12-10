---
type: lesson
title: "Add using Azure.AI.Projects where AsAIAgent is called"
created: "2026-12-10"
description: "AsAIAgent on AIProjectClient needs using Azure.AI.Projects or it binds to the wrong IChatClient overload"
origin: internal
sensitivity: public
relates_to: []
---

## Content

Always add `using Azure.AI.Projects;` in any file that calls `AsAIAgent(...)`.

The `AsAIAgent` extension for `AIProjectClient` lives in the `Azure.AI.Projects` namespace (inside the Microsoft.Agents.AI.Foundry assembly), not in `Microsoft.Agents.AI`. With only `using Microsoft.Agents.AI;` the compiler silently binds `.AsAIAgent(...)` to an unrelated `IChatClient` overload from another package. The result is misleading errors (CS1061, CS1739, CS1929, for example "does not have a parameter named 'model'") that look like an API or version mismatch.

Applies to every `src/AgentFrameworkCheatsheet/Samples/StepNN_*.cs` file that creates an agent from the Foundry project client.
