# Pattern: Orchestrator + Sub-Agent Delegation

> **Problem:** A single agent running all 13 phases in one conversation will fill its
> context window, lose accuracy, and become unreliable. Complex multi-phase workflows
> exceed the capacity of any single context window.
>
> **Solution:** Use a lightweight orchestrator agent that delegates each phase to
> specialized sub-agents, each running in their own context window.

---

## How It Works

### Architecture

```
┌─────────────────────────────────────────────────┐
│               ORCHESTRATOR AGENT                 │
│                                                  │
│  Responsibilities:                               │
│  • Display welcome banner                        │
│  • Manage progress file                          │
│  • Delegate phases to sub-agents                 │
│  • Summarize results to engineer                 │
│  • Compact context between phases                │
│  • Detect improvements                           │
│                                                  │
│  Does NOT:                                       │
│  • Execute phase details itself                  │
│  • Hold sub-agent reports in memory              │
│  • Read full reference docs unless necessary     │
└──────────┬──────────────────┬────────────────────┘
           │                  │
    ┌──────▼──────┐    ┌──────▼──────┐
    │ Sub-Agent 1 │    │ Sub-Agent 2 │    ...
    │ (Phase 1)   │    │ (Phase 2)   │
    │             │    │             │
    │ Own context │    │ Own context │
    │ Own tools   │    │ Own tools   │
    │             │    │             │
    │ Returns:    │    │ Returns:    │
    │ Summary     │    │ Summary     │
    └─────────────┘    └─────────────┘
```

### Delegation Flow

```
Orchestrator reads progress file
    ↓
Identifies next phase to execute
    ↓
Constructs a detailed prompt for the sub-agent:
  - Which reference doc to read
  - Which steps to execute (only unchecked ones)
  - What OS and role context to use
  - What format to return results in
    ↓
Launches sub-agent
    ↓
Sub-agent completes work in its own context
    ↓
Sub-agent returns structured report:
  - Step | Status (PASS/FAIL/SKIP) | Details
  - Errors encountered
  - Notes for progress file
    ↓
Orchestrator updates progress file
    ↓
Orchestrator summarizes to engineer
    ↓
Orchestrator compacts and moves to next phase
```

### Sub-Agent Prompt Template

```
Read the reference doc at {REFERENCE_DOC_PATH}, specifically the section
for Phase {N}: {Phase Name}.

Also read the progress file at {PROGRESS_FILE_PATH}
to see what's already done.

Then execute the following steps for a {OS} engineer:
- {list only the unchecked steps for this phase}

For each step:
1. Run the detection/verification command
2. If the tool is missing or wrong version, install it
3. Report what was done

Return a structured report:
- Step | Status (PASS/FAIL/SKIPPED) | Details
- Any errors or issues encountered
- Suggested notes to add to the progress file
```

---

## Terminal vs. Read-Only Sub-Agents

Not all sub-agents have the same capabilities:

| Sub-Agent Type | Capabilities                | Use For                       |
| -------------- | --------------------------- | ----------------------------- |
| **Explore**    | File search, read, grep     | Read-only phases (5, 7-9, 11) |
| **Terminal**   | All above + terminal access | Install/build phases (1-4, 6) |
| **Browser**    | All above + browser tools   | Product walkthrough (11)      |

**Critical rule:** Never delegate a terminal-required phase to a read-only sub-agent.
The orchestrator must run terminal commands itself or use a terminal-capable sub-agent.

---

## Why This Pattern Matters

| Single Agent                    | Orchestrator + Sub-Agents            |
| ------------------------------- | ------------------------------------ |
| Context fills by Phase 4        | Each phase gets full context         |
| Quality degrades over time      | Consistent quality per phase         |
| Must hold all docs in memory    | Docs loaded on-demand per phase      |
| Can't parallelize               | Could parallelize independent phases |
| One failure corrupts everything | Phase-level isolation                |
| No specialization               | Sub-agents can be specialized        |

---

## Implementation Guidelines

1. **Keep the orchestrator thin** — it should only manage flow, progress, and summaries.
   All actual work happens in sub-agents.

2. **Structured return format** — sub-agents should return reports in a consistent format
   so the orchestrator can parse them efficiently.

3. **Include context in every delegation** — sub-agents don't remember previous phases.
   Include OS, role, team, and any relevant notes in every delegation prompt.

4. **Handle sub-agent failures gracefully** — if a sub-agent reports failures, the orchestrator
   should note them in the progress file and ask the engineer how to proceed.

5. **Match sub-agent capabilities to phase requirements** — don't send a read-only agent
   to install software.

---

## Adoption Checklist

- [ ] Define your orchestrator agent file with phase list and delegation map
- [ ] Create reference docs for each phase (loaded by sub-agents on-demand)
- [ ] Define a structured report format for sub-agent returns
- [ ] Map each phase to the appropriate sub-agent type (read-only, terminal, browser)
- [ ] Add error handling for sub-agent failures in the orchestrator
- [ ] Test the delegation by running each phase independently
