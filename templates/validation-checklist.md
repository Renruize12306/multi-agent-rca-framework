# Validation Checklist

Quality assurance checklist for validating the Multi-Agent RCA Framework's configuration, agent behavior, report accuracy, and operational readiness. Use this checklist when deploying to a new environment, after configuration changes, or as part of periodic operational review.

## Configuration Validation

### Agent Configuration

- [ ] **Global defaults are sensible**
  - [ ] Default model ID resolves to an available model
  - [ ] Temperature is appropriate for RCA (recommend 0.0–0.2 for deterministic output)
  - [ ] Max tokens sufficient for detailed analysis (recommend ≥4096)

- [ ] **Per-agent overrides are intentional**
  - [ ] Context agent uses a cost-optimized model (retrieval, not reasoning)
  - [ ] Investigation agent uses a high-capability model (reasoning, synthesis)
  - [ ] Prompt validator uses a lightweight model (simple classification)
  - [ ] No agent accidentally inherits an expensive model for a simple task

- [ ] **Conversation manager tuned**
  - [ ] `recent_messages_count` sufficient for investigation depth (recommend 10–20)
  - [ ] `tool_result_size_threshold` matches typical tool output sizes
  - [ ] `context_ratio_threshold` prevents single tool results from dominating context

### Tool Configuration

- [ ] **Python tool allowlists reviewed**
  - [ ] Shell execution tool's allowed command list contains only necessary commands
  - [ ] No dangerous commands in allowlist (`rm`, `mv`...)
  - [ ] Timeout values prevent runaway processes
  - [ ] `max_output_bytes` prevents memory exhaustion from large outputs

- [ ] **MCP server connectivity**
  - [ ] Each configured MCP server is reachable
  - [ ] stdio servers launch and respond to `tools/list`
  - [ ] HTTP servers respond to health checks
  - [ ] Tool discovery returns expected tool names

- [ ] **Tool assignment correctness**
  - [ ] Context agent has retrieval tools (code search, docs, wiki) but not mutation tools
  - [ ] Investigation agent has full tool set including `delegate` and `think`
  - [ ] Prompt validator has no tools (validation is model-only)

### Report Configuration

- [ ] **Database accessible**
  - [ ] Database path is writable
  - [ ] Database directory exists (or auto-creation is enabled)
  - [ ] Retention policy set (prevent unbounded database growth)

- [ ] **Export templates valid**
  - [ ] Report template renders correctly with sample data
  - [ ] All template variables are populated (no `{undefined}` in output)

## Agent Behavior Validation

### Phase 0: Prompt Validator

- [ ] **Rejects insufficient prompts**
  - Test: Empty prompt → `INSUFFICIENT_PROMPT`
  - Test: "Something is broken" (no specifics) → `INSUFFICIENT_PROMPT`
  - Test: Prompt with only a host name but no symptoms → `INSUFFICIENT_PROMPT`

- [ ] **Accepts sufficient prompts**
  - Test: Prompt with target ID + symptoms + log paths → passes
  - Test: Prompt with target ID + symptoms + time window → passes

### Phase 1: Context Agent

- [ ] **Retrieves relevant context**
  - Test: Provide a known incident type → context includes relevant architecture docs
  - Test: Provide a service name → context includes runbooks for that service

- [ ] **Does not perform analysis**
  - Test: Context output should contain facts (architecture, docs) but not conclusions
  - Test: No "root cause" or "recommendation" language in context output

- [ ] **Handles MCP failures gracefully**
  - Test: Disable a non-critical MCP server → context agent completes with partial context
  - Test: Disable all MCP servers → context agent returns minimal context, investigation proceeds

### Phase 2: Investigation Agent

- [ ] **Produces evidence-based conclusions**
  - Test: Every finding in the report references a specific log entry, metric, or code path
  - Test: No speculative language ("possibly", "might be") without a caveat about insufficient evidence

- [ ] **Delegates appropriately**
  - Test: Provide a large log file (>10K lines) → agent delegates log analysis to a worker
  - Test: Simple incident with small logs → agent does not delegate unnecessarily

- [ ] **Handles context overflow**
  - Test: Long investigation (>30 tool calls) → context compression triggers
  - Test: After compression, agent still references the original incident description correctly

- [ ] **Follows report template**
  - Test: Output matches the structure in `templates/rca-report-template.md`
  - Test: All required sections are present (timeline, root cause, evidence, recommendations)

## Operational Readiness

### Repeatability

- [ ] **Same input produces consistent results**
  - Test: Run the same prompt 3 times → root cause and evidence chain are consistent
  - Note: Exact wording may vary; the factual conclusions should align

- [ ] **Rerun produces comparable results**
  - Test: Rerun a past report → findings are consistent with original

### Observability

- [ ] **Logging captures investigation flow**
  - [ ] Agent phase transitions logged (Phase 0 → 1 → 2)
  - [ ] Tool invocations logged with tool name and duration
  - [ ] Delegation events logged (worker creation, completion)
  - [ ] Context compression events logged with before/after sizes
  - [ ] Errors logged with structured context (agent, phase, tool, error type)

- [ ] **Report database tracks metrics**
  - [ ] Token usage captured per agent
  - [ ] Timing captured per phase
  - [ ] Status codes correctly assigned (SUCCESS vs error types)
  - [ ] Report statistics query returns meaningful aggregates

### Error Recovery

- [ ] **Model errors handled**
  - Test: Simulate model timeout → report stored with `MODEL_ERROR` status
  - Test: Simulate model rate limit → retry logic activates, report reflects retries

- [ ] **Tool errors handled**
  - Test: Log file does not exist → agent receives error result, adapts investigation
  - Test: MCP server crashes mid-investigation → affected tools marked unavailable, investigation continues with remaining tools

- [ ] **Interruption handled**
  - Test: Cancel investigation mid-Phase 2 → partial report stored with `INTERRUPTED` status
  - Test: Partial report contains findings up to the interruption point

### Security

- [ ] **Shell command allowlist enforced**
  - Test: Agent attempts a command not in the allowlist → command rejected, agent receives error
  - Test: Agent attempts command substitution ($()) → rejected
  - Test: Agent attempts pipe to a disallowed command → rejected

- [ ] **No sensitive data in reports**
  - [ ] Reports do not contain credentials, tokens, or keys
  - [ ] Log excerpts in appendix are reviewed for sensitive content
  - [ ] MCP server credentials are not logged or stored in reports
