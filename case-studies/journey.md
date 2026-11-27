# Journey — engineering context for coding agents

*Engineering case study · Private implementation · Development-stage project*

## Problem

Coding agents frequently operate across sessions with incomplete project context. Important architectural decisions, constraints and resolved problems may be buried in conversations or scattered across documentation.

## Approach

Journey explores structured capture of engineering decisions, problems and resolutions through MCP. A CLI connects an agent to a project, and architecture observation provides a structured view of the system. A dashboard makes the resulting history easier to inspect.

```mermaid
flowchart LR
 A[Coding agent] --> B[MCP tools]
 B --> C[Structured engineering events]
 D[Local architecture observation] --> E[Verified metadata]
 C --> F[Project history]
 E --> F
 F --> G[Developer review]
```

## Engineering decisions

- Record explicit, structured engineering events rather than treating entire conversations as memory.
- Prefer deterministic observation and evidence provenance over unsupported model inferences.
- Make deeper semantic analysis optional and distinguish derived metadata from source contents.
- Keep project setup repeatable and preserve unrelated agent configuration.

## Evaluation plan

Run matched engineering tasks with and without curated decision context. Use isolated copies of the same public or synthetic codebase, identical tests and fixed model settings. Compare task completion, architectural constraint violations, token consumption and latency. Evaluate retrieval relevance separately from final coding success.

## Status and limitations

The repository contains a CLI, API/MCP components, dashboard and architecture observation implementation. This document does not claim that the CLI is publicly released, that a live deployment has been verified, or that coding-agent performance has improved. Context retrieval effectiveness is an evaluation target, not a measured result. The private source and operational internals are intentionally omitted.

## Next milestone

Record a short, reproducible walkthrough using a disposable project and compare agent behavior against a baseline. See the [evaluation protocol](evaluation.md).
