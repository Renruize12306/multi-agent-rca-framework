# RCA Report Template

Standardized output template for Multi-Agent RCA Framework investigations. This template defines the structure that the Investigation Agent produces as its final output. Reports are stored in the SQLite database and can be exported in Markdown or JSON format.

---

## Report Header

```
Report ID:       {YYYYMMDD-HHMMSS-hash}
Status:          {SUCCESS | MODEL_ERROR | SYSTEM_ERROR | INTERRUPTED | INSUFFICIENT_PROMPT}
Generated:       {ISO 8601 timestamp}
Configuration:   {config file path}
Tags:            {comma-separated tags}
```

---

## 1. Incident Summary

| Field | Value |
|-------|-------|
| **Target Identifier** | {device/service/host ID} |
| **Incident Description** | {original user prompt, verbatim} |
| **Investigation Scope** | {what was investigated and what was out of scope} |
| **Time Window** | {start} — {end} |

---

## 2. Timeline of Events

Chronological sequence of significant events identified during investigation. Each entry must reference specific evidence.

| Timestamp (UTC) | Event | Source | Evidence Reference |
|-----------------|-------|--------|-------------------|
| {timestamp} | {description of event} | {log file / metric / code path} | {exact log line, metric value, or code reference} |
| {timestamp} | {description of event} | {source} | {evidence} |
| ... | ... | ... | ... |

---

## 3. Root Cause Analysis

### 3.1 Root Cause Statement

{One-paragraph statement of the root cause. Must be specific and actionable, not vague. Must directly reference evidence from Section 2.}

### 3.2 Evidence Chain

The root cause conclusion is supported by the following evidence chain:

1. **Observation**: {what was observed}
   - **Evidence**: {specific log entry, metric, or code reference}
   - **Source**: {file path, line number, or metric name}

2. **Observation**: {what was observed}
   - **Evidence**: {specific evidence}
   - **Source**: {source}

3. ... {continue as needed}

### 3.3 Contributing Factors

Factors that contributed to the incident but are not the root cause:

- {contributing factor 1} — Evidence: {reference}
- {contributing factor 2} — Evidence: {reference}

### 3.4 Ruled-Out Hypotheses

Hypotheses that were investigated and ruled out, with reasoning:

| Hypothesis | Evidence Against | Conclusion |
|-----------|-----------------|------------|
| {hypothesis} | {evidence that rules it out} | Ruled out |
| ... | ... | ... |

---

## 4. Affected Components

| Component | Impact | Evidence |
|-----------|--------|----------|
| {service/component name} | {description of impact} | {evidence reference} |
| ... | ... | ... |

---

## 5. Recommendations

### Immediate Actions

Actions to resolve the current incident:

- [ ] {action 1} — Rationale: {why this addresses the root cause}
- [ ] {action 2} — Rationale: {rationale}

### Preventive Measures

Longer-term changes to prevent recurrence:

- [ ] {measure 1} — Addresses: {which root cause / contributing factor}
- [ ] {measure 2} — Addresses: {which factor}

---

## 6. Investigation Metadata

| Metric | Value |
|--------|-------|
| **Total Duration** | {wall clock time} |
| **Phase 1 (Context) Duration** | {time} |
| **Phase 2 (Investigation) Duration** | {time} |
| **Model Calls (Context Agent)** | {count} |
| **Model Calls (Investigation Agent)** | {count} |
| **Model Calls (Worker Agents)** | {count} |
| **Total Input Tokens** | {count} |
| **Total Output Tokens** | {count} |
| **Tools Used** | {list of tools invoked} |
| **Delegated Subtasks** | {count and brief descriptions} |
| **Context Compressions** | {number of times context manager triggered compression} |

---

## 7. Appendix: Raw Evidence

### Log Excerpts

```
{Key log excerpts referenced in the report, with file paths and line numbers}
```

### Code References

```
{Relevant code paths with file and line references}
```

### Delegated Worker Reports

#### Worker 1: {subtask description}

- **Status**: {completed | partial | failed}
- **Findings**: {summary of worker findings}
- **Evidence**: {evidence references}

#### Worker 2: {subtask description}

- ...

---

