# Architecture

This document describes the multi-agent RCA workflow architecture — how phases are sequenced, what tools each agent uses, how subtasks are delegated, and how context is managed across a long investigation. For the engineering rationale behind these choices, see [Design Principles](design-principles.md).

## Workflow Overview

The framework decomposes root cause analysis into a **three-phase, multi-agent workflow**:

| Phase | Agent | Purpose | Model | Exit Condition |
|-------|-------|---------|-------|----------------|
| Phase 0 | Prompt Validator | Verify sufficient input (log paths, incident IDs, time window) | Lightweight | Pass: proceed. Fail: `INSUFFICIENT_PROMPT` |
| Phase 1 | Context Agent | Gather domain knowledge — architecture, runbooks, component relationships | Cost-optimized | Structured context document produced |
| Phase 2 | Investigation Agent | Evidence-based technical analysis with tool use and delegation | High-capability | RCA report with timeline, root cause, recommendations |

**Key design**: Phase 1 output is a **structured summary**, not a raw conversation. The investigation agent starts Phase 2 with a clean context window containing only the compressed domain knowledge + original incident description.

## Phase Details

### Phase 0: Prompt Validation

Before any expensive agent work begins, the workflow validates that the user's prompt contains actionable information:

- Log file paths or log source identifiers
- Incident or ticket identifiers
- Time window for the incident
- Target system or service name

If any required information is missing, the workflow exits with a specific error message (e.g., "prompt is missing log file paths") rather than proceeding to an investigation that will fail.

### Phase 1: Context Agent

The context agent **gathers and organizes domain knowledge without performing analysis**. This phase is strictly retrieval — the agent collects information, it does not reason about root cause.

**Tools available**:

| Tool | Purpose |
|------|---------|
| Code search (MCP) | Understand the codebase — find relevant services, configurations, error handlers |
| Documentation / Runbook lookup (MCP) | Retrieve operational runbooks, architecture docs, troubleshooting guides |
| Cloud resource metadata | Describe service topology, instance configurations, deployment state |

**Output**: A structured context document containing:
- System architecture overview (components, dependencies, communication patterns)
- Relevant runbook summaries
- Component ownership and escalation paths
- Known failure modes and recent changes

### Phase 2: Investigation Agent

The investigation agent performs **deep technical analysis** using the Phase 1 context and the full tool set.

**Tools available**:

| Tool | Purpose | When to Use |
|------|---------|------------|
| Log analysis | Read, filter, parse log files by pattern/time/severity | Correlating errors, tracing request flows, identifying anomalies |
| Shell execution | Run allowed commands (`grep`, `awk`, `jq`, `curl`, etc.) | Data extraction, format conversion, quick checks |
| Code search (MCP) | Search and retrieve specific code files | Tracing error paths, checking configurations, reviewing recent changes |
| Runbook / Wiki (MCP) | Look up operational documentation | Finding known remediation steps, checking past incident patterns |
| Cloud resource access | Query cloud APIs for resource state, metrics, configs | Checking service health, scaling status, config drift, recent deployments |
| `think` | Record observations and evidence before forming conclusions | Building evidence chains, testing hypotheses against evidence |
| `delegate` | Spawn a worker agent for a focused subtask | Large log analysis, deep code inspection, parallel evidence collection |

**Output**: Structured RCA report (see [`templates/rca-report-template.md`](../templates/rca-report-template.md)).

## Delegation Pattern

The investigation agent can delegate focused subtasks to **worker agents**:

```
Investigation Agent (main)
    │
    ├── identifies subtask: "analyze 50K-line auth log for session errors"
    │       │
    │       └── Worker Agent 1
    │             input: parent's original prompt + focused task
    │             tools: log analysis, think
    │             output: structured findings + evidence references
    │             → returned to parent
    │
    ├── identifies subtask: "check deployment history for config changes"
    │       │
    │       └── Worker Agent 2
    │             input: parent's original prompt + focused task
    │             tools: cloud resource access, shell execution
    │             output: structured findings + evidence references
    │             → returned to parent
    │
    └── integrates all findings into RCA report
```

**Worker lifecycle**:
1. Main agent identifies a bounded, detail-intensive subtask
2. Worker agent is created with the parent's original prompt + focused task description
3. Worker executes independently with its own context window
4. Worker returns structured findings (observations, evidence references, status)
5. Main agent integrates findings into the overall investigation

**Why delegation over inline analysis**: A 50K-line log analysis within the main investigation conversation would consume most of the context window, crowding out the broader investigation. Workers keep the main agent focused on synthesis.

## Context Management

Long investigations (20+ tool calls) fill the model's context window with tool results and intermediate reasoning. The framework uses a **structured compression strategy**:

### What is preserved

| Category | Treatment | Rationale |
|----------|-----------|-----------|
| Initial user prompt | Always preserved in full | This is the anchor — losing it causes the agent to lose focus |
| Recent N messages | Always preserved | These contain the active analysis thread |
| Middle conversation | Compressed via chunked summarization | Older context available as summaries |
| Large tool results (>10KB) | Compressed first | Tool outputs are often verbose and redundant |

### Compression pipeline

When context exceeds the threshold:

1. **Large tool result compression** — Results exceeding the size threshold (default: 10KB or >30% of context) are replaced with structured summaries
2. **Chunked summarization** — Middle conversation messages are split into chunks, each summarized by the model
3. **Verification** — Post-compression size is checked. If still over threshold, repeat with more aggressive parameters.

### Context for workers

When a worker is spawned, it receives:
- The parent's original incident prompt (preserved)
- The focused task description
- Access to the same tool set (or a specified subset)

The worker does **not** inherit the parent's full conversation history — this is the key benefit. Each worker starts with a clean context window focused on its specific subtask.

## Data Flow

```
[User provides incident description]
         │
         ▼
[Phase 0: Validate prompt — sufficient info?]
    │                        │
    │ yes                    │ no
    ▼                        ▼
[Phase 1: Context Agent]    [Exit: INSUFFICIENT_PROMPT]
  tools: code search, docs, cloud metadata
  model: cost-optimized
  output: structured context document
         │
         ▼
[Phase 2: Investigation Agent]
  input: Phase 1 context + original prompt
  tools: log analysis, shell, code search, docs, cloud access, think, delegate
  model: high-capability
         │
         ├── delegate → [Worker: focused subtask] → findings
         ├── delegate → [Worker: focused subtask] → findings
         │
         ▼
[Structured RCA Report]
  timeline, root cause, evidence chain,
  affected components, recommendations
```

## Tool Access Patterns

Tools are accessed through two mechanisms:

### Built-in Python tools

Direct function calls within the framework. Configured via YAML (allowed commands, timeouts, output limits).

| Tool | Input | Output |
|------|-------|--------|
| Log analysis | path, pattern, time_range, max_lines | Matched entries with line numbers, timestamps |
| Shell execution | command, timeout | stdout, stderr, exit code |
| Data parser | path, filters | Structured records |
| `think` | thought (free text) | Acknowledged |
| `delegate` | task_description, context, tools | Findings, evidence_references, status |

> See [`schemas/python-tool-contracts.yaml`](../schemas/python-tool-contracts.yaml) for full interface contracts.

### MCP tools (external)

External services accessed via the Model Context Protocol. Configured in YAML as MCP servers (stdio for local, HTTP for remote). Tools are namespaced as `@server_name/tool_name`.

Common MCP tool categories for RCA:

| Category | Example Tools | Source |
|----------|--------------|--------|
| Code search | `@code/search`, `@code/get_file`, `@code/list_repos` | Code search MCP server |
| Documentation | `@docs/get_document`, `@docs/search_metadata` | Runbook/wiki MCP server |
| Cloud resources | `@cloud/describe_instance`, `@cloud/get_metrics` | Cloud API MCP server |

> See [`schemas/mcp-tool-integration.yaml`](../schemas/mcp-tool-integration.yaml) for MCP integration patterns.

## Configuration

Hierarchical YAML with global defaults and per-agent overrides:

```yaml
# Global model defaults
agent:
  model:
    provider: "<your-llm-provider>"
    model_id: "<your-high-capability-model>"
    temperature: 0.1

# Per-agent overrides
agents:
  context:
    model:
      model_id: "<your-cost-optimized-model>"   # cheaper for retrieval
  investigation:
    conversation_manager:
      recent_messages_count: 15
      tool_result_size_threshold: 10000          # compress results > 10KB

# MCP servers
mcpServers:
  my_code_search:
    type: stdio
    command: "<your-mcp-executable>"
  my_docs:
    type: http
    url: "https://<your-docs-service>/mcp"

# Tool configuration
tools:
  shell_tool:
    allowed_commands: [grep, awk, jq, curl, cat, head, tail]
    timeout_seconds: 30
```

> See [`schemas/agent-config-schema.yaml`](../schemas/agent-config-schema.yaml) for the full configuration schema.
