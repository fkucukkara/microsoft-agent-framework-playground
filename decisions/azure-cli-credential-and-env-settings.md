---
type: decision
title: "Samples use AzureCliCredential and environment-variable settings"
created: "2026-12-10"
status: accepted
description: "All samples authenticate with AzureCliCredential and read deployment, agent and project settings from environment variables with defaults"
origin: internal
sensitivity: public
relates_to: []
---

## Decision

Every sample authenticates through `AzureCliCredential` (`az login`) via the shared `AgentConfig.CreateProjectClient()`. Settings come from environment variables with sensible defaults:

- `AZURE_OPENAI_DEPLOYMENT_NAME` (default `gpt-5-mini`)
- `FOUNDRY_PROJECT_ENDPOINT` (default derived from the account endpoint)
- `FOUNDRY_AGENT_NAME` (default is the predefined prompt agent used by Step 8)

Keys and secrets are never hardcoded. New samples reuse `Configuration/AgentConfig.cs` instead of wiring their own clients.

## Rationale

`AzureCliCredential` reuses the developer's existing `az login` session and avoids the credential-probing latency of `DefaultAzureCredential`. Environment variables keep per-developer values out of source and let the cheatsheet run unchanged against different Foundry projects. One shared factory keeps endpoint and credential wiring in a single place.

## Alternatives considered

- `DefaultAzureCredential`: slower because it probes several credential sources.
- API keys: rejected because secrets must not live in the repo.
- Per-sample client construction: duplicates wiring across `Samples/StepNN_*.cs`.

## Consequences

- Running the samples requires `az login` first.
- Production code should swap in a specific credential such as `ManagedIdentityCredential`.
- `AgentConfig.Endpoint` currently has the env-var lookup commented out and a hardcoded project endpoint. This is a known deviation from the decision.
