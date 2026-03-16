# Multi-Agent RCA Framework

## Introduction

You have a production incident — a service is down, latency has spiked, authentication is failing. Root cause analysis requires correlating signals across logs, code, runbooks, metrics, and cloud resources. A single LLM call can't do this: the investigation is too long, the evidence too scattered, and the context window too small.

**This repository shows you how to structure a multi-agent workflow for root cause analysis (RCA)** — decomposing the investigation into phases with specialized agents, each with access to the tools it needs (log analysis, code search, runbook lookup, cloud resource access, shell commands). The framework coordinates context handoff between phases, delegates focused subtasks to worker agents, and produces a structured, evidence-based report.

**Philosophy: Follow Evidence (Fe-RCA)** — every conclusion must trace back to specific log entries, metrics, or code artifacts. No speculation.

## What This Repository Contains

This is a **design reference**, not a runnable codebase. It includes:

- **Workflow architecture** — three-phase investigation (prompt validation → context building → evidence-based investigation) with delegation to worker agents
- **Tool contracts** — interface schemas for the tools agents use during investigation (log analysis, shell execution, code search, runbook/wiki access, cloud resource queries)
- **Report template** — structured output format with timeline, evidence chain, root cause, and recommendations
- **Operational checklists** — pre/during/post investigation checklists and quality validation

## The RCA Workflow

![Architecture Overview](assets/architecture-overview.svg)

> Diagram source: [`assets/architecture-overview.mmd`](assets/architecture-overview.mmd) (Mermaid)

### Phase 0: Prompt Validation

A lightweight check validates that the user's request contains sufficient information (log paths, incident identifiers, time window) before proceeding. If insufficient, the workflow exits early rather than wasting compute on an investigation that will fail.

### Phase 1: Context Agent

- **Purpose**: Gather domain-specific context *without performing analysis*
- **Input**: User's incident description
- **Output**: Structured domain knowledge — system architecture, component relationships, relevant runbooks
- **Tools**: Code search, documentation/wiki lookup, cloud resource metadata
- **Model**: Cost-optimized (smaller, faster) — this is a retrieval task, not a reasoning task

### Phase 2: Investigation Agent

- **Purpose**: Perform deep, evidence-based technical analysis
- **Input**: Phase 1 context + original incident description
- **Output**: Structured RCA report with timeline, root cause, evidence chain, recommendations
- **Tools**: Log analysis, shell commands, code search, runbook/wiki lookup, cloud resource access
- **Model**: High-capability (larger) — this requires reasoning over complex evidence
- **Delegation**: Can spawn focused worker agents for subtasks (e.g., "analyze this 50K-line log for authentication errors")

### Delegation to Workers

When the investigation agent identifies a detail-intensive subtask, it delegates to a **worker agent** rather than attempting it within its own context:

1. Investigation agent identifies a focused subtask
2. Worker agent is created with the parent's original prompt + focused task description
3. Worker runs independently with its own context window — no context pollution to parent
4. Worker returns structured findings to the parent
5. Parent integrates findings into the overall investigation

**Why delegation**: A single agent analyzing a 50K-line log within an ongoing investigation will exhaust its context window. Workers keep the main agent focused on synthesis while handling detail-intensive subtasks.

## Investigation Tools

The investigation agents have access to several categories of tools:

| Tool Category | Purpose | Examples |
|---------------|---------|---------|
| **Log analysis** | Read, filter, and parse log files | Filter by pattern/time range, parse structured logs (JSON, syslog) |
| **Shell execution** | Execute allowed commands for data extraction | `grep`, `awk`, `jq`, `curl` — restricted to an allowlist |
| **Code search** (via MCP) | Search and retrieve code from indexed repositories | Full-text search, file retrieval, repo listing |
| **Runbook / Wiki** (via MCP) | Look up operational documentation | Search runbooks by keyword, retrieve specific documents |
| **Cloud resource access** | Query cloud service APIs for resource state, configs, metrics | Describe instances, check service status, query monitoring APIs |
| **Reasoning** (`think`) | Agent scratchpad for recording observations and evidence | Agent records evidence chains before forming conclusions |
| **Delegation** (`delegate`) | Spawn a worker agent for a focused subtask | Delegate log analysis, code inspection, or metric correlation |

Tools are accessed through two mechanisms:
- **Built-in Python tools**: Log analysis, shell execution, data parsing, `think`, `delegate`
- **MCP tools**: Code search, documentation, wiki, and other external services accessed via the Model Context Protocol. Tools are namespaced as `@server_name/tool_name`

## Context Management

Long investigations (20+ tool calls) fill the model's context window. The framework uses a structured compression strategy:

```
┌─────────────────────────────────────────────┐
│ Always Preserved: Initial User Prompt       │
│ (incident description, log paths, IDs)      │
├─────────────────────────────────────────────┤
│ Compressed: Middle Conversation History     │
│ (chunked summarization of older exchanges)  │
├─────────────────────────────────────────────┤
│ Always Preserved: Recent N Messages         │
│ (latest findings, active analysis thread)   │
└─────────────────────────────────────────────┘
```

- **Initial prompt**: Always preserved — this is the anchor for the entire investigation
- **Recent messages**: Always preserved — these contain the active analysis thread
- **Middle messages**: Compressed via summarization — older context available as summaries
- **Large tool results** (>10KB): Compressed first, since tool outputs are often verbose

## RCA Report Output

The investigation produces a structured report with:

1. **Incident Summary** — target, description, scope, time window
2. **Timeline of Events** — chronological events with evidence references
3. **Root Cause Analysis** — root cause statement, evidence chain, contributing factors, ruled-out hypotheses
4. **Affected Components** — with impact and evidence
5. **Recommendations** — immediate actions and preventive measures
6. **Investigation Metadata** — duration, token usage, tools used, delegated subtasks

> See [`templates/rca-report-template.md`](templates/rca-report-template.md) for the full template.

## Repository Structure

```
multi-agent-rca-framework/
├── README.md                              ← This file
├── docs/
│   ├── architecture.md                    ← Workflow architecture, phases, data flow
│   └── design-principles.md              ← Engineering rationale and trade-off analysis
├── schemas/
│   ├── agent-config-schema.yaml          ← Configuration schema (agents, tools, MCP servers)
│   ├── python-tool-contracts.yaml        ← Interface contracts for built-in Python tools
│   └── mcp-tool-integration.yaml         ← MCP server integration and discovery patterns
├── templates/
│   ├── rca-report-template.md            ← Structured output template for RCA reports
│   ├── investigation-checklist.md        ← Pre/during/post investigation checklist
│   └── validation-checklist.md           ← Quality assurance checklist
├── assets/
│   ├── architecture-overview.svg         ← Workflow architecture diagram (rendered)
│   └── architecture-overview.mmd         ← Mermaid source
├── LICENSE                                ← Apache License 2.0
└── NOTICE                                 ← De-identification and copyright notice
```

## Artifact Index

| Artifact | Type | Description |
|----------|------|-------------|
| [Architecture](docs/architecture.md) | Documentation | Workflow phases, data flow, delegation pattern, context management |
| [Design Principles](docs/design-principles.md) | Documentation | Evidence-based philosophy, phase separation, delegation rationale |
| [Agent Config Schema](schemas/agent-config-schema.yaml) | Schema | Configuration for agents, tools, and MCP servers |
| [Python Tool Contracts](schemas/python-tool-contracts.yaml) | Schema | Interface contracts for built-in tools (log analysis, shell, data parsing) |
| [MCP Tool Integration](schemas/mcp-tool-integration.yaml) | Schema | MCP server discovery, namespacing, transport modes |
| [RCA Report Template](templates/rca-report-template.md) | Template | Structured report output format |
| [Investigation Checklist](templates/investigation-checklist.md) | Template | Operational checklist for running investigations |
| [Validation Checklist](templates/validation-checklist.md) | Template | Quality assurance checklist |

## Design Principles

> See [`docs/design-principles.md`](docs/design-principles.md) for detailed rationale.

- **Evidence-based**: Every conclusion must reference specific log entries, metrics, or code — no speculation
- **Phase separation**: Context building and investigation are distinct phases with different agents and models
- **Delegation over bloat**: Subtasks are delegated to focused workers rather than overloading a single agent's context
- **Config-driven**: Agent models, tools, and MCP servers are all configurable via YAML
- **Fail fast**: Prompt validation catches insufficient input before expensive investigation begins
- **Context preservation**: Intelligent compression ensures the initial incident description and recent findings are never lost

## De-identification Notice

This repository contains **generalized workflow patterns, tool interface specifications, and reusable templates** informed by experience in industrial environments. All employer-specific system names, internal URLs, proprietary configurations, and sensitive operational data have been removed. The patterns demonstrated here are applicable to any organization building multi-agent RCA workflows.

## License

Apache License 2.0. See [LICENSE](LICENSE).
