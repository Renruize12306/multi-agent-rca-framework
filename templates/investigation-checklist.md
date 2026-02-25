# Investigation Checklist

Operational checklist for conducting RCA investigations using the Multi-Agent RCA Framework. Covers pre-investigation setup, execution monitoring, and post-investigation validation.

## Pre-Investigation

### Input Validation

- [ ] **Incident description is specific**
  - [ ] Contains target identifier (device ID, host name, service name)
  - [ ] Specifies time window or approximate incident time
  - [ ] Describes observed symptoms (not just "something is broken")
  - [ ] Includes paths to relevant log files (if known)

- [ ] **Configuration reviewed**
  - [ ] Correct model IDs specified for each agent phase
  - [ ] MCP server endpoints reachable (test with a dry-run or connectivity check)
  - [ ] Tool allowlists appropriate for the target environment
  - [ ] Conversation manager thresholds tuned for expected investigation depth

- [ ] **Access verified**
  - [ ] Log files readable by the framework process
  - [ ] MCP servers responsive (code search, documentation, wiki)
  - [ ] Shell commands in allowlist are available on the host
  - [ ] Report database path is writable

### Environment Preparation

- [ ] **Log files staged**
  - [ ] Relevant logs collected to a known path
  - [ ] Log rotation has not truncated the incident time window
  - [ ] Compressed logs (`.gz`) decompressed if the log reader does not handle compression

- [ ] **Template selected**
  - [ ] Prompt template matches the incident type (generic, auth-specific, performance, etc.)
  - [ ] Template variables (target ID, time range) ready to populate

## During Investigation

### Phase 0: Prompt Validation

- [ ] **Validation passed**
  - [ ] If `INSUFFICIENT_PROMPT` returned, review and enrich the incident description
  - [ ] Common gaps: missing log paths, ambiguous time window, no target identifier

### Phase 1: Context Building

- [ ] **Context agent completed**
  - [ ] Output contains system architecture relevant to the incident
  - [ ] Relevant runbooks / documentation retrieved
  - [ ] No errors accessing MCP servers

- [ ] **Context quality check** (manual, optional)
  - [ ] Is the context relevant to the incident, or is it generic boilerplate?
  - [ ] Are the correct components and services identified?
  - [ ] If context is poor, consider: is the MCP server returning useful results?

### Phase 2: Investigation

- [ ] **Investigation progressing**
  - [ ] Agent is citing specific log entries (not generating plausible-sounding fakes)
  - [ ] Evidence references are real (spot-check a few log line numbers)
  - [ ] Delegation occurring for large analysis tasks (if expected)
  - [ ] No excessive tool call loops (agent repeating the same query)

- [ ] **Context management**
  - [ ] If investigation is long (>20 tool calls), check for context compression events in logs
  - [ ] If agent seems to lose focus, the initial prompt may have been compressed — consider restarting with more recent_messages_count

## Post-Investigation

### Report Validation

- [ ] **Report completeness**
  - [ ] Timeline of events populated with specific timestamps
  - [ ] Root cause statement is specific and actionable (not vague)
  - [ ] Evidence chain traces conclusion to specific log entries / metrics / code
  - [ ] Ruled-out hypotheses documented with reasoning
  - [ ] Recommendations are actionable and linked to findings

- [ ] **Evidence verification** (critical)
  - [ ] Spot-check 3-5 evidence references against actual log files
  - [ ] Verify that cited log line numbers correspond to the claimed content
  - [ ] Confirm that code references point to actual files and functions
  - [ ] Check that timestamps in the timeline are consistent and chronological

- [ ] **Report stored**
  - [ ] Report ID appears in the report listing
  - [ ] Tags applied for future filtering (e.g., `production`, `critical`)
  - [ ] Report exported if needed (e.g., markdown format)

### Quality Assessment

- [ ] **Investigation thoroughness**
  - [ ] Were all relevant log files analyzed?
  - [ ] Were alternative hypotheses explored before settling on root cause?
  - [ ] Did delegation occur where it should have (large log files, focused subtasks)?
  - [ ] Were MCP tools used effectively (code search, runbook retrieval)?

- [ ] **Actionability**
  - [ ] Can an engineer act on the recommendations without further investigation?
  - [ ] Are immediate actions distinguished from preventive measures?
  - [ ] Is the root cause specific enough to write a fix?

### Iteration (if needed)

- [ ] **Refinement triggers**
  - [ ] Root cause is vague → rerun with more specific prompt or additional log files
  - [ ] Evidence is thin → check if relevant logs were accessible; adjust tool configuration
  - [ ] Investigation timed out → increase model token limits or delegate more aggressively
  - [ ] Wrong focus area → adjust prompt template to direct attention to the right components

- [ ] **Rerun**
  - [ ] Rerun the report with updated configuration and tag for comparison
  - [ ] Compare with previous report to assess improvement
