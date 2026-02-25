# Design Principles

This document captures the engineering rationale and trade-off analysis behind the Multi-Agent RCA Framework.

## Core Principles

### 1. Evidence-Based: Follow Evidence (Fe-RCA)

**Decision**: Every conclusion in an RCA report must reference specific log entries, metrics, code artifacts, or system states. Agents are instructed never to speculate.

**Rationale**: Root cause analysis is only useful if its findings are verifiable. Speculative conclusions lead to incorrect remediations, wasted engineering time, and eroded trust in automated analysis. By enforcing that every claim traces to evidence, the framework produces reports that engineers can independently verify.

**Implementation**:
- System prompts for investigation agents include explicit instructions to cite evidence
- The `think` tool provides a structured scratchpad where agents record evidence before forming conclusions
- Report templates require evidence references for each finding

**Trade-off**: Strict evidence requirements can cause agents to produce no conclusion when evidence is ambiguous. This is preferable to producing an unfounded conclusion — the report explicitly marks areas where evidence is insufficient.

### 2. Phase Separation: Context Before Analysis

**Decision**: Context building (Phase 1) and technical investigation (Phase 2) are handled by separate agents with different models, tools, and context strategies.

**Rationale**:
- **Cost optimization**: Context gathering is a retrieval task suited to smaller, faster models. Investigation requires deeper reasoning suited to larger models. Using a single high-capability model for both wastes compute.
- **Context isolation**: The context agent produces a structured summary, not a raw conversation. This summary is a compressed, high-signal input for the investigation agent, which starts with a clean context window.
- **Failure isolation**: If context gathering fails (e.g., MCP server unreachable), the investigation phase is never attempted, saving cost and preventing hallucinated analysis.

**Anti-pattern avoided**: "Single-agent monolith" where one agent gathers context and investigates in the same conversation. This leads to context exhaustion on complex incidents because the agent's context fills with retrieval results before analysis begins.

### 3. Delegation Over Bloat

**Decision**: When the investigation agent identifies a focused, detail-intensive subtask, it delegates to a worker agent rather than attempting the subtask within its own context.

**Rationale**:
- **Context preservation**: Analyzing a 50K-line log file within the main investigation conversation would consume most of the context window, crowding out the broader investigation narrative
- **Parallel potential**: Worker agents can theoretically execute in parallel for independent subtasks
- **Focused precision**: A worker with a narrow task description and its own context window produces more thorough analysis than a distracted main agent

**Trade-off**: Delegation introduces overhead — worker creation, context cloning, and result integration. For small subtasks (< 2K tokens), inline analysis is more efficient. The investigation agent is instructed to delegate only when the subtask is substantial enough to justify the overhead.

### 4. Config-Driven: No Hardcoded Behavior

**Decision**: Agent models, tool sets, MCP server configurations, conversation manager parameters, and shell command allowlists are all specified in YAML configuration. No behavior is hardcoded.

**Rationale**:
- **Environment adaptation**: Different operational environments have different tool access, model availability, and security constraints. Configuration makes the framework portable.
- **Experimentation**: Model selection, temperature, context window sizes, and summarization strategies can be tuned without code changes, enabling rapid iteration.
- **Auditability**: A YAML configuration file is a complete, readable specification of how an RCA run will behave. This supports reproducibility and post-incident review.

**Implementation**: Pydantic models validate configuration at load time, providing clear error messages for invalid or missing values. Global defaults reduce boilerplate while per-agent overrides enable fine-tuning.

> See [`schemas/agent-config-schema.yaml`](../schemas/agent-config-schema.yaml) for the configuration schema.

### 5. Fail Fast: Validate Before Expensive Work

**Decision**: Phase 0 (prompt validation) catches insufficient input before any agent work begins. Tool availability is validated at agent build time, not at first use.

**Rationale**:
- **Cost avoidance**: A single investigation run can consume significant tokens. Catching a missing log file path or ambiguous incident description before Phase 1 starts saves the entire cost of a failed run.
- **User experience**: Early, specific error messages ("prompt is missing log file paths") are more actionable than late failures ("investigation agent produced no results after 45 tool calls")
- **Build-time tool validation**: If a required MCP server is unreachable or a tool name is misspelled, the agent fails to build rather than failing mid-investigation when the tool is first called

### 6. Context Preservation Under Pressure

**Decision**: The conversation manager implements a structured compression strategy that always preserves the initial incident description and recent messages, compressing only the middle conversation history.

**Rationale**: In long investigations (20+ tool calls), the model's context window fills with tool results and intermediate reasoning. Naive truncation (drop oldest messages) loses the original incident description, causing the agent to lose focus. Naive summarization (summarize everything) loses recent findings that inform the next analysis step.

**The compromise**:
- **Initial prompt**: Always preserved in full — this is the anchor for the entire investigation
- **Recent N messages**: Always preserved — these contain the active analysis thread
- **Middle messages**: Compressed via chunked summarization — older context is available as summaries rather than raw transcripts
- **Large tool results**: Compressed first, since tool outputs are often verbose and redundant

**Trade-off**: Summarization is lossy. The agent may lose details from early investigation steps. This is mitigated by the `think` tool, which agents use to record key findings before they are compressed away.

## Key Engineering Trade-Offs

| Decision | Alternative Considered | Why This Approach |
|----------|----------------------|-------------------|
| Multi-phase workflow | Single-agent monolith | Context isolation, cost optimization, failure isolation |
| Chunked summarization for context | Simple truncation, sliding window | Preserves both initial context and recent findings |
| SQLite for report storage | Filesystem (JSON files), PostgreSQL | Zero-config, embedded, sufficient for single-user/team scale |
| YAML for configuration | TOML, JSON, Python config | Human-readable, supports comments, hierarchical nesting |
| Pydantic for config validation | Manual validation, dataclasses | Rich error messages, type coercion, nested model support |
| Strands Agents SDK | LangChain, custom agent loop | Lightweight, tool-first design, native MCP support |
| Thread-local for tool scoping | Global tool registry, dependency injection | Simple, avoids complex DI framework, supports concurrent agents |
| Click for CLI | argparse, Typer | Mature, composable command groups, good help generation |

## Failure Handling Philosophy

1. **Fail fast at validation boundaries**: Prompt validation (Phase 0) and tool availability checks (build time) catch issues before expensive work begins
2. **Capture and report, don't crash**: Model errors, tool failures, and interruptions are captured in the report database with appropriate status codes (`MODEL_ERROR`, `SYSTEM_ERROR`, `INTERRUPTED`)
3. **Retry selectively**: Empty model responses are retried (up to a configurable limit) because they are often transient. Tool failures are not retried at the framework level — the agent decides whether to retry, try alternative tools, or note the failure
4. **Degrade gracefully on context overflow**: When context compression cannot reduce below the threshold, the conversation manager logs a warning and proceeds with best-effort context rather than failing the entire investigation
5. **Observable failures**: Every error path logs structured context (agent phase, tool name, error type, stack trace) for post-incident debugging of the framework itself
