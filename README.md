# Multi-Agent RCA Framework

A de-identified reference framework for repeatable, evidence-based multi-agent root cause analysis (RCA), defined through role decomposition, tool contracts, verification checkpoints, and reusable report templates. The framework coordinates context-building, technical investigation, and delegation of subtasks across agents with intelligent context management.

The multi-agent architecture — autonomous agents with distinct roles coordinating through structured interfaces — is a generalizable agent-based system pattern applicable beyond RCA to any domain requiring multi-step investigation and analytical decision-making.

**Philosophy**: Follow Evidence (Fe-RCA) — every conclusion must trace back to log entries, metrics, or code artifacts.

## Repository Structure

This repository publishes de-identified architectural patterns, interface specifications, reusable templates, and operational checklists — the methodology and framework design that make multi-agent RCA repeatable and auditable.

```
multi-agent-rca-framework/
├── README.md                              ← This file: framework overview
├── docs/
│   ├── architecture.md                    ← Component architecture, data flow, deployment
│   └── design-principles.md              ← Engineering rationale and trade-off analysis
├── schemas/
│   ├── agent-config-schema.yaml          ← Hierarchical YAML configuration specification
│   ├── python-tool-contracts.yaml        ← Interface contracts for built-in Python tools
│   └── mcp-tool-integration.yaml         ← MCP server integration and discovery patterns
├── templates/
│   ├── rca-report-template.md            ← Structured output template for RCA reports
│   ├── investigation-checklist.md        ← Pre/during/post investigation operational checklist
│   └── validation-checklist.md           ← Quality assurance and operational readiness checklist
├── assets/
│   ├── architecture-overview.svg         ← System architecture diagram (rendered)
│   ├── architecture-overview.mmd         ← Mermaid source for architecture diagram
│   ├── context-management.svg           ← Context compression visualization (rendered)
│   └── context-management.mmd           ← Mermaid source for context management diagram
├── LICENSE                                ← Apache License 2.0
└── NOTICE                                 ← De-identification and copyright notice
```

### Artifact Index

| Artifact | Type | Description |
|----------|------|-------------|
| [`docs/architecture.md`](docs/architecture.md) | Architecture documentation | Component breakdown, data flow, delegation pattern, configuration model |
| [`docs/design-principles.md`](docs/design-principles.md) | Design rationale | Engineering trade-offs, failure handling philosophy, decision records |
| [`schemas/agent-config-schema.yaml`](schemas/agent-config-schema.yaml) | Configuration schema | Full YAML configuration specification with global defaults and per-agent overrides |
| [`schemas/python-tool-contracts.yaml`](schemas/python-tool-contracts.yaml) | Tool interface contract | Input/output schemas for built-in Python tools (log analysis, shell execution, data parsing, reasoning, delegation) |
| [`schemas/mcp-tool-integration.yaml`](schemas/mcp-tool-integration.yaml) | Integration specification | MCP server discovery, namespacing, transport modes, error handling |
| [`templates/rca-report-template.md`](templates/rca-report-template.md) | Report template | Structured output format: timeline, evidence chain, root cause, recommendations |
| [`templates/investigation-checklist.md`](templates/investigation-checklist.md) | Operational checklist | Pre-investigation setup, execution monitoring, post-investigation validation |
| [`templates/validation-checklist.md`](templates/validation-checklist.md) | QA checklist | Configuration validation, agent behavior validation, operational readiness |
| [`assets/architecture-overview.svg`](assets/architecture-overview.svg) | Architecture diagram | System component diagram (rendered SVG) |
| [`assets/context-management.svg`](assets/context-management.svg) | Process diagram | Context compression before/after visualization (rendered SVG) |

## Motivation

Incident root cause analysis in production systems is time-intensive, requiring engineers to correlate signals across logs, code, runbooks, and system architecture. A single LLM call cannot maintain the context needed for deep investigation. This framework decomposes RCA into a multi-phase, multi-agent workflow where specialized agents handle distinct responsibilities — domain context building, technical investigation, log analysis, and code inspection — while a coordination layer manages context, delegation, and report generation.

## Architecture

![Architecture Overview](assets/architecture-overview.svg)

> Diagram source: [`assets/architecture-overview.mmd`](assets/architecture-overview.mmd) (Mermaid) | Full documentation: [`docs/architecture.md`](docs/architecture.md)

## Multi-Agent Workflow

### Phase 0: Prompt Validation

A lightweight agent validates that the user's request contains sufficient information (e.g., log file paths, incident identifiers) before proceeding. If insufficient, the workflow exits early with an `INSUFFICIENT_PROMPT` status rather than wasting compute.

### Phase 1: Context Agent (Domain Analysis)

- **Purpose**: Builds domain-specific context without performing analysis
- **Input**: User's incident description
- **Output**: Structured domain knowledge — system architecture, component relationships, troubleshooting guides
- **Model**: Uses a smaller, faster model (cost optimization)
- **Constraint**: Strictly prevented from analyzing; only gathers and organizes context

### Phase 2: Investigation Agent (Technical Analysis)

- **Purpose**: Performs deep technical investigation using Phase 1 context
- **Input**: Domain context + original incident description
- **Tools**: Log analysis, shell commands, code search (via MCP), documentation search (via MCP)
- **Delegation**: Can spawn focused worker agents for subtasks (e.g., analyzing a large log file independently)
- **Context Management**: Intelligent conversation manager preserves initial prompt and recent messages while compressing middle context
- **Output**: Structured RCA report with timeline, root cause, affected components, and recommendations

> See [`templates/rca-report-template.md`](templates/rca-report-template.md) for the report output format.

### Delegation Pattern

The Investigation Agent can delegate subtasks to worker agents:

1. Main agent identifies a focused subtask (e.g., "analyze this 50k-line log for authentication errors")
2. Worker agent is created with cloned conversation context and the same tool set
3. Worker receives the parent's original request for context plus the focused task
4. Worker completes analysis and returns results to parent
5. Parent integrates findings into the overall investigation

This prevents context pollution — the main agent's conversation stays focused while workers handle deep-dive subtasks.

## Key Components

### Agent Builder (Fluent API)

Declarative agent construction with validation:

```
AgentBuilder(config, "investigation")
    .with_tools([tool_names], required=True)
    .with_system_prompt_func(generator)
    .with_agent_type(AgentType.DELEGATABLE)
    .with_conversation_manager(ConversationManagerType.RCA)
    .with_empty_response_retry(max_retries=2)
    .build()
```

- Tool availability validation at build time
- Per-agent model overrides (cost optimization: cheaper models for simpler phases)
- Conversation manager configuration per agent
- Automatic retry on empty responses

> See [`schemas/agent-config-schema.yaml`](schemas/agent-config-schema.yaml) for the full configuration schema.

### Agent Tools Manager

Unified management for Python tools and MCP server tools:

- **Dynamic scoping** via thread-local storage for agent context
- **Lazy MCP initialization** — servers start only when their tools are first requested
- **Dual transport**: stdio (local dev) and HTTP (cloud deployment)
- **Tool namespacing**: MCP tools accessed as `@server_name/tool_name`

> See [`schemas/python-tool-contracts.yaml`](schemas/python-tool-contracts.yaml) for Python tool interface contracts and [`schemas/mcp-tool-integration.yaml`](schemas/mcp-tool-integration.yaml) for MCP integration patterns.

### Conversation Manager (Context Control)

The `RCAConversationManager` implements intelligent context reduction:

- **Always preserves**: Initial user prompt (incident description) + most recent N messages
- **On context overflow**: Compresses large tool results (>10KB or >30% of context), then summarizes middle messages via chunked summarization
- **Cloneable**: Worker agents receive a clone of the parent's conversation strategy
- **Result structure**: `[Initial Prompt] + [Compressed Summary] + [Recent Messages]`

![Context Management](assets/context-management.svg)

> Diagram source: [`assets/context-management.mmd`](assets/context-management.mmd)

### Report System

Optional report tracking module for auditability: status, timing, evidence links, and rerun metadata. Reports are persisted locally and support tagging, filtering, and export for post-investigation review.

> See [`templates/investigation-checklist.md`](templates/investigation-checklist.md) and [`templates/validation-checklist.md`](templates/validation-checklist.md) for operational checklists.

## Configuration

Hierarchical YAML configuration with global defaults and per-agent overrides:

```yaml
agent:
  model:
    provider: "<your-llm-provider>"
    model_id: "<your-high-capability-model>"
    temperature: 0.1

agents:
  context:
    model:
      model_id: "<your-cost-optimized-model>"   # cheaper model for context phase
  investigation:
    conversation_manager:
      recent_messages_count: 15
      tool_result_size_threshold: 10000

# Add your own MCP servers for code search, documentation, etc.
mcpServers:
  <your_code_search_server>:
    type: stdio                    # or http for remote services
    command: "<your-mcp-executable>"
    args: ["<your-args>"]
  <your_docs_server>:
    type: http
    url: "https://<your-service>/mcp"

# Configure built-in Python tools
tools:
  <your_shell_tool>:
    allowed_commands: [<your-allowed-commands>]
    timeout_seconds: 30

# Report storage
reports:
  database_path: "~/.agentic-rca/reports.db"
```

> See [`schemas/agent-config-schema.yaml`](schemas/agent-config-schema.yaml) for the complete configuration specification.

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3.12+ |
| Agent Framework | Strands Agents SDK |
| LLM Provider | Pluggable (any LLM API) |
| Tool Protocol | MCP (Model Context Protocol) |
| Configuration | Pydantic, YAML |
| CLI | Click |
| TUI | Textual |
| Report Storage | SQLite |
| Template Engine | Jinja2 |

## Design Principles

> See [`docs/design-principles.md`](docs/design-principles.md) for detailed rationale and trade-off analysis.

- **Evidence-based**: Every conclusion must reference specific log entries, metrics, or code — no speculation.
- **Phase separation**: Context building and investigation are distinct phases with different agents, models, and context strategies.
- **Delegation over bloat**: Subtasks are delegated to focused workers rather than overloading a single agent's context.
- **Config-driven**: Agent models, tools, MCP servers, and conversation parameters are all configurable — no hardcoded behavior.
- **Fail fast**: Prompt validation catches insufficient input before expensive investigation begins.
- **Context preservation**: Intelligent compression ensures the initial incident description and recent findings are never lost.

## De-identification Notice

This repository contains **generalized architectural patterns, interface specifications, and reusable templates** informed by experience in industrial environments. All employer-specific system names, internal URLs, proprietary configurations, and sensitive operational data have been removed or replaced with synthetic equivalents. The patterns demonstrated here are applicable to any organization building multi-agent RCA workflows.

## License

Apache License 2.0. See [LICENSE](LICENSE).
