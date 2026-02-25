# Architecture

This document describes the component architecture, multi-phase workflow, agent coordination, and context management strategies of the Multi-Agent RCA Framework.

## System Overview

The framework decomposes root cause analysis into a multi-phase, multi-agent workflow where specialized agents handle distinct responsibilities. It consists of five layers:

1. **CLI / API Layer** — User-facing interface for triggering analysis and managing reports
2. **Orchestration Layer** — Workflow engine that sequences agent phases and manages lifecycle
3. **Agent Layer** — Specialized agents (context, investigation, worker) built via a fluent API
4. **Tool Layer** — Python tools and MCP server tools unified under a single access manager
5. **Storage Layer** — SQLite-backed report database for persistence, analytics, and export

## Component Breakdown

### 1. Workflow Orchestrator

The orchestrator drives the multi-phase RCA lifecycle. It is responsible for sequencing agent invocations, passing context between phases, and capturing the final report.

**Phase progression**:

| Phase | Agent | Purpose | Exit Condition |
|-------|-------|---------|----------------|
| Phase 0 | Prompt Validator | Verify sufficient input information | Pass: proceed; Fail: `INSUFFICIENT_PROMPT` |
| Phase 1 | Context Agent | Build domain knowledge (architecture, runbooks, component relationships) | Structured context document produced |
| Phase 2 | Investigation Agent | Evidence-based technical analysis with delegation | RCA report with timeline, root cause, recommendations |

**Orchestrator responsibilities**:
- Load and validate hierarchical YAML configuration
- Instantiate agents via the Agent Builder
- Pass Phase 1 output as input context to Phase 2
- Capture timing, token usage, and status for the report database
- Handle interruption, model errors, and system errors gracefully

### 2. Agent Builder (Fluent API)

Declarative agent construction with build-time validation:

```
AgentBuilder(config, "investigation")
    .with_tools([tool_names], required=True)
    .with_system_prompt_func(generator)
    .with_agent_type(AgentType.DELEGATABLE)
    .with_conversation_manager(ConversationManagerType.RCA)
    .with_empty_response_retry(max_retries=2)
    .build()
```

| Method | Purpose |
|--------|---------|
| `with_tools(names, required)` | Attach tools by name; validates availability at build time |
| `with_system_prompt_func(fn)` | Attach a callable that generates the system prompt dynamically |
| `with_agent_type(type)` | Set agent capability: `STANDARD` or `DELEGATABLE` |
| `with_conversation_manager(type)` | Select context management strategy |
| `with_model_override(model_id)` | Override the global model for this agent (cost optimization) |
| `with_empty_response_retry(n)` | Retry on empty model responses up to n times |
| `build()` | Validate all required fields and construct the agent |

**Validation at build time**:
- All declared tools must be resolvable via the Agent Tools Manager
- Required tools cause a hard failure if unavailable; optional tools emit a warning
- System prompt function must be callable
- Delegatable agents must have a conversation manager configured

### 3. Agent Tools Manager

Unified management layer for Python-native tools and MCP server tools:

| Capability | Mechanism |
|-----------|-----------|
| **Dynamic scoping** | Thread-local storage provides per-agent tool context |
| **Lazy MCP initialization** | MCP servers start only when their tools are first requested |
| **Dual transport** | stdio for local development; HTTP for cloud deployment |
| **Tool namespacing** | MCP tools accessed as `@server_name/tool_name` |
| **Tool registry** | Central catalog of all available tools (Python + MCP) |
| **Availability check** | Build-time validation that requested tools exist |

**Python tools** (built-in):

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| Log analysis tool | Read and filter log files | path, pattern, time_range, max_lines |
| Shell execution tool | Execute allowed shell commands for data extraction | command, timeout |
| Data parser tool | Parse structured data records (e.g., login sessions, binary logs) | path, filters |
| `think` | Agent scratchpad for structured reasoning | thought (free text) |
| `delegate` | Spawn a focused worker agent for a subtask | task_description, context |

**MCP tools** (external, configured via YAML):

MCP servers expose domain-specific tools (code search, documentation retrieval, wiki access) through the Model Context Protocol. The framework discovers available tools at MCP server initialization and registers them in the unified tool catalog.

> See [`schemas/python-tool-contracts.yaml`](../schemas/python-tool-contracts.yaml) and [`schemas/mcp-tool-integration.yaml`](../schemas/mcp-tool-integration.yaml) for tool interface specifications.

### 4. Conversation Manager (Context Control)

The `RCAConversationManager` implements intelligent context window management to prevent context overflow during long investigations.

**Strategy**: Preserve investigation-critical context while compressing less relevant history.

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
├─────────────────────────────────────────────┤
│ Always Preserved: Active Tool Results       │
│ (results from tools invoked in recent turns)│
└─────────────────────────────────────────────┘
```

**Context reduction pipeline** (triggered when context exceeds threshold):

1. **Large tool result compression**: Tool results exceeding the size threshold (default: 10KB or >30% of context) are replaced with structured summaries
2. **Chunked summarization**: Middle conversation messages are split into chunks and each chunk is summarized by the model
3. **Verification**: Post-reduction context size is checked; if still over threshold, the process repeats with more aggressive parameters

**Cloning for delegation**: When a worker agent is spawned, it receives a clone of the parent's conversation manager configuration plus the parent's original prompt for context continuity.

### 5. Report System

Optional report tracking module for auditability. Reports capture status, timing, evidence links, and rerun metadata. Key capabilities:

- **Persistence**: Local storage (e.g., SQLite) for investigation results and metadata
- **Tagging and filtering**: Organize reports by tags; filter by status, date, or custom criteria
- **Export**: Render reports in configurable output formats (e.g., Markdown, JSON)
- **Rerun support**: Re-execute a past analysis with the same or modified configuration

> See [`templates/rca-report-template.md`](../templates/rca-report-template.md) for the output report format.

## Data Flow

```
[User provides incident description via CLI]
         │
         ▼
[Orchestrator: load config, validate prompt (Phase 0)]
         │
         ▼
[Context Agent (Phase 1): gather domain knowledge]
  │  tools: code_search, documentation, wiki
  │  model: cost-optimized (e.g., Haiku)
  │  output: structured context document
  │
  ▼
[Investigation Agent (Phase 2): evidence-based analysis]
  │  input: Phase 1 context + original prompt
  │  tools: log analysis, shell execution, code search, docs, think, delegate
  │  model: high-capability (e.g., Sonnet)
  │
  ├── [Worker Agent: focused subtask]
  │     input: parent context + focused task description
  │     output: subtask findings returned to parent
  │
  ├── [Worker Agent: focused subtask]
  │     ...
  │
  ▼
[Report Generator: structure findings into RCA report]
         │
         ▼
[Report Database: persist with metadata, timing, tokens]
```

## Delegation Pattern (Detail)

The Investigation Agent can delegate focused subtasks to worker agents when it identifies a self-contained analysis unit:

1. **Task identification**: Main agent identifies a bounded subtask (e.g., "analyze authentication errors in this 50K-line log file")
2. **Worker creation**: A new agent is created with cloned conversation context and the same tool set
3. **Context transfer**: Worker receives the parent's original incident description plus the focused task instruction
4. **Isolated execution**: Worker runs with its own context window — its analysis does not pollute the parent's conversation
5. **Result return**: Worker completes analysis and returns structured findings to the parent
6. **Integration**: Parent incorporates worker findings into the overall investigation narrative

**Why delegation over single-agent deep dive**: A single agent attempting to analyze a 50K-line log within an ongoing investigation will exhaust its context window. Delegation keeps the main agent's context focused on high-level synthesis while workers handle detail-intensive subtasks.

## Configuration Model

Hierarchical YAML with inheritance:

```
Global Defaults (agent.model, agent.conversation_manager)
    └── Per-Agent Overrides (agents.context.model, agents.investigation.conversation_manager)
         └── Per-Tool Config (tools.<tool_name>.allowed_commands)
              └── MCP Server Config (mcpServers.<server_name>.type, .command, .args)
                   └── Report Config (reports.database_path)
```

Per-agent model overrides enable cost optimization: the Context Agent can use a smaller, cheaper model for knowledge gathering while the Investigation Agent uses a high-capability model for reasoning.

> See [`schemas/agent-config-schema.yaml`](../schemas/agent-config-schema.yaml) for the full configuration schema.
