# Pattern: Context Compaction

> **Problem:** AI agents have limited context windows. Onboarding spans 13 phases with hundreds
> of steps — far more than any context window can hold. Without management, the agent becomes
> confused, drops steps, or repeats itself.
>
> **Solution:** Actively manage the context window by compacting after each phase and recovering
> from a minimal set of source-of-truth files.

---

## How It Works

### The Two Source-of-Truth Files

The entire system rests on two files that survive compaction:

1. **The Agent Definition** — the orchestrator file that defines phases, delegation strategy,
   and behavioral rules. This is the agent's "identity."
2. **The Progress File** — the persistent state of the onboarding, with every step checked
   or unchecked, plus notes and improvement suggestions.

Everything else — sub-agent reports, terminal outputs, file contents, intermediate reasoning —
is ephemeral and can be discarded after being summarized.

### Proactive Compaction (After Every Phase)

```
Phase N completes
    ↓
Update progress file (mark steps ✅, add notes)
    ↓
Summarize outcome to engineer (2-3 sentences)
    ↓
Compact: discard all Phase N details from context
    ↓
Reload: agent definition + progress file
    ↓
Proceed to Phase N+1 with clean context
```

### Reactive Compaction (When Context is Full)

```
Context window is ~80% full mid-phase
    ↓
Save in-progress state to progress file (note where you stopped)
    ↓
Compact: discard details, keep essentials
    ↓
Reload: agent definition + progress file
    ↓
Resume from where you left off
```

---

## Why This Pattern Matters

| Without Compaction                | With Compaction                       |
| --------------------------------- | ------------------------------------- |
| Agent forgets early phases        | Every phase starts fresh              |
| Context fills up by Phase 4       | All 13 phases fit                     |
| Sub-agent reports consume space   | Reports summarized and discarded      |
| Can't resume across conversations | Progress file enables full resumption |
| Quality degrades as context grows | Quality stays consistent              |

---

## Implementation Guidelines

1. **Keep source-of-truth files small** — the agent definition should be concise. Reference docs
   are loaded on-demand, not preloaded.

2. **Sub-agent delegation is a compaction strategy** — each sub-agent runs in its own context
   and returns only a summary report, not the full execution trace.

3. **Progress file is the journal** — it captures everything that matters: what was done,
   what failed, what needs notes. After compaction, it's the only record.

4. **Never compact the agent file or progress file** — these are always reloaded after any
   compaction event. They are the minimum viable context.

5. **Summarize before discarding** — always write the summary (to progress file and to the
   engineer) before compacting. Don't discard information that hasn't been persisted.

---

## Adoption Checklist

- [ ] Identify your two source-of-truth files (agent definition + progress file)
- [ ] Design the progress file to capture all state needed to resume
- [ ] Add proactive compaction instructions after each phase in the agent definition
- [ ] Add reactive compaction instructions for mid-phase overflow
- [ ] Add post-compaction recovery steps (reload both files)
- [ ] Test by running a full onboarding and verifying context stays manageable
