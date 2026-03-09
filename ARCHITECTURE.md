# Architecture

How the onboarding agent system works, how the patterns connect, and why
the design is the way it is.

---

## System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     VS Code + AI Agent                       │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐     │
│  │           ORCHESTRATOR AGENT                        │     │
│  │           (onboarding.agent.md)                     │     │
│  │                                                     │     │
│  │  • Manages the 13-phase flow                        │     │
│  │  • Delegates to sub-agents                          │     │
│  │  • Compacts context between phases                  │     │
│  │  • Detects improvement opportunities                │     │
│  └──────┬────────────┬──────────────┬──────────────────┘     │
│         │            │              │                         │
│    ┌────▼───┐  ┌─────▼────┐  ┌─────▼──────┐                 │
│    │Sub-    │  │Sub-       │  │Sub-         │                 │
│    │Agent:  │  │Agent:     │  │Agent:       │                 │
│    │Setup   │  │Explore    │  │Browser      │                 │
│    │(1-4,6) │  │(5,7-9,13)│  │(11)         │                 │
│    └────────┘  └──────────┘  └─────────────┘                 │
│                                                              │
│  ┌────────────────────────────────┐                          │
│  │     REFERENCE DOCUMENTS        │  Loaded on-demand        │
│  │  • Tool Access                 │  per phase               │
│  │  • Teams & Channels            │                          │
│  │  • Product Walkthrough         │                          │
│  │  • First Feature               │                          │
│  │  • Deployment Model            │                          │
│  │  • Project Onboarding          │                          │
│  └────────────────────────────────┘                          │
│                                                              │
│  ┌────────────────────────────────┐                          │
│  │     PROGRESS FILE              │  Persistent state        │
│  │     (onboarding-progress.md)   │  Survives across         │
│  │                                │  conversations           │
│  │  Current: Phase 4, Step 4.2    │                          │
│  └────────────────────────────────┘                          │
│                                                              │
│  ┌────────────────────────────────┐                          │
│  │     SKILL: ENVIRONMENT SETUP   │  Deep expertise          │
│  │     (skills/environment-setup) │  for setup phases        │
│  └────────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────┘
```

---

## Data Flow

### Session Start (New Conversation)

```
Agent starts
    │
    ├── Read orchestrator file (onboarding.agent.md)
    │   └── This is the system prompt — always loaded
    │
    ├── Check: does progress file exist?
    │   ├── NO → Create from template → Start Phase 1
    │   └── YES → Read it → Find first unchecked step
    │                │
    │                ├── Phase 1-6 unchecked → Resume env setup
    │                ├── Phase 7-9 unchecked → Resume access/comms
    │                ├── Phase 10 unchecked → Resume product
    │                └── Phase 11-12 unchecked → Resume feature
    │
    └── Welcome engineer → Summarize current state → Proceed
```

### Phase Execution

```
Orchestrator identifies next phase (e.g., Phase 3)
    │
    ├── Load reference doc for Phase 3
    │   └── .github/agents/onboarding-references/relevant-doc.md
    │
    ├── Construct sub-agent prompt:
    │   ├── Reference doc to read
    │   ├── Unchecked steps only
    │   ├── Engineer context (OS, role, team)
    │   └── Expected return format
    │
    ├── Launch sub-agent
    │   └── Sub-agent operates in own context window
    │       ├── Reads reference doc
    │       ├── Executes steps (terminal commands, file ops)
    │       ├── Returns structured report
    │       └── Context discarded after return
    │
    ├── Orchestrator receives report
    │   ├── Update progress file (check off steps)
    │   ├── Add notes for any issues
    │   ├── Add improvement suggestions
    │   └── Summarize to engineer
    │
    └── Compact context → Ready for next phase
```

### Context Compaction Cycle

```
                    ┌────────────────────┐
                    │  Phase N Complete   │
                    └────────┬───────────┘
                             │
                    ┌────────▼───────────┐
                    │  Update Progress   │
                    │  File              │
                    └────────┬───────────┘
                             │
                    ┌────────▼───────────┐
                    │  Summarize to      │
                    │  Engineer          │
                    └────────┬───────────┘
                             │
                    ┌────────▼───────────┐
                    │  COMPACT           │
                    │  Discard phase     │
                    │  details from      │
                    │  context           │
                    └────────┬───────────┘
                             │
                    ┌────────▼───────────┐
                    │  RELOAD            │
                    │  • Agent file      │
                    │  • Progress file   │
                    └────────┬───────────┘
                             │
                    ┌────────▼───────────┐
                    │  Phase N+1         │
                    │  (clean context)   │
                    └────────────────────┘
```

---

## Pattern Interactions

The patterns aren't independent — they reinforce each other:

```
Context Compaction ──────────────────── Progress Persistence
        │                                       │
        │  Progress file is what survives       │
        │  compaction — data that isn't          │
        │  in the progress file is lost.        │
        │                                       │
Orchestrator Delegation ─────────────── Context Compaction
        │                                       │
        │  Sub-agents run in their own          │
        │  context windows = natural            │
        │  compaction boundaries.               │
        │                                       │
Detection-First ─────────────────────── Compounding Engineering
        │                                       │
        │  When detection fails, the agent      │
        │  notes it as an improvement.          │
        │  Next onboarding has the fix.         │
        │                                       │
Product Understanding ───────────────── First Feature
        │                                       │
        │  The product walkthrough gives        │
        │  context that makes the first         │
        │  feature comprehensible.              │
        │                                       │
Security Boundaries ─────────────────── MCP Integration
        │                                       │
        │  MCP servers handle credentials.      │
        │  Security boundaries ensure           │
        │  they're never exposed.               │
        │                                       │
Progress Persistence ────────────────── Compounding Engineering
        │                                       │
        │  The improvement suggestions          │
        │  section in the progress file         │
        │  IS the compounding mechanism.        │
```

---

## Why This Architecture?

### Why Not Just a README?

A README is passive. The engineer reads it, follows some steps, gets stuck, asks someone
on Slack, waits for a response, tries again. This can take days.

An agent is active. It reads the README, detects what's installed, runs commands,
handles errors, adapts to the engineer's environment, and doesn't go to lunch.

### Why Not One Giant Script?

Scripts are brittle. They assume a specific OS, specific versions, specific state.
When they fail, the error message is usually unhelpful.

An agent can detect the current state, choose the right approach for the OS,
explain what it's doing, handle errors gracefully, and ask for help when stuck.

### Why Sub-Agents?

A single agent running 13 phases fills its context window by Phase 4.
Quality degrades. Steps get skipped. The agent begins hallucinating.

Sub-agents give each phase a full context window. The orchestrator stays
lightweight. Quality is consistent from Phase 1 to Phase 13.

### Why a Progress File?

Conversations end. Browsers crash. Engineers go home and come back tomorrow.
Without persistent state, the agent starts from scratch.

The progress file is a 200-line Markdown file that captures everything needed
to resume from any point. It's the cheapest possible persistence mechanism.

---

## Scaling Considerations

### Adding New Phases

1. Add a section to the progress template
2. Create a reference document (if needed)
3. Add the phase to the orchestrator's phase map
4. Map it to the appropriate sub-agent type

### Adding New Roles

1. Add role-specific guidance to relevant reference docs
2. Update the environment setup skill's role matrix
3. Add role detection to Phase 5 orientation

### Multi-Repository Organizations

For organizations with multiple repos:

1. Create a shared blueprint repo (this one)
2. Each product repo has its own reference docs
3. The orchestrator loads docs from the current repo
4. The progress file is repo-specific

### Large Teams (50+ Engineers per Year)

At scale, compounding engineering becomes critical. Track metrics:

- Time to first build (Phase 4)
- Time to first feature (Phase 12)
- Number of improvements per onboarding
- Number of Slack questions during onboarding (should approach zero)
