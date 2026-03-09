# Pattern: Progress Persistence & Resumability

> **Problem:** Onboarding takes hours or days. Conversations end, connections drop, context
> resets. Without persistent state, the agent starts from scratch every time.
>
> **Solution:** Persist all progress to a file that survives across conversations.
> The agent can resume from exactly where the engineer left off.

---

## How It Works

### The Progress File

A structured Markdown file that serves as the single source of truth for onboarding state:

```markdown
# Onboarding Progress

## Engineer Info

| Field   | Value      |
| ------- | ---------- |
| Name    | Jane Doe   |
| OS      | macOS      |
| Role    | Backend    |
| Team    | Platform   |
| Started | 2026-03-09 |

## Phase 1: Prerequisites

- [x] 1.1 Detect OS — macOS 15.7
- [x] 1.2 Check Git — v2.42.0
- [ ] 1.3 Check SSH Keys ← Resume here

## Notes

Agent encountered SSH key issue — see Improvement #1.

## Improvement Suggestions

1. [NOTED] SSH key generation step unclear on macOS Sequoia
```

### Resume Protocol

```
Agent starts
    ↓
Check: does progress file exist?
    ├── YES: Read it → find first unchecked step → resume
    └── NO: Create from template → start Phase 1
```

### State Transitions

Each step can be in one of three states:

| State                | Markdown           | Meaning                        |
| -------------------- | ------------------ | ------------------------------ |
| Not started          | `- [ ] 1.3`        | Step hasn't been attempted     |
| Completed            | `- [x] 1.3`        | Step passed successfully       |
| Completed with notes | `- [x] 1.3 — note` | Passed with additional context |

**There is no "failed" state.** Failed steps remain unchecked with a note explaining the failure.
This keeps the resume protocol simple: find the first `- [ ]`.

---

## Template vs. Instance

The system uses two files:

| File                              | Purpose                    | Committed?      | Created By |
| --------------------------------- | -------------------------- | --------------- | ---------- |
| `ONBOARDING-PROGRESS.template.md` | Template with empty steps  | Yes             | Repo owner |
| `onboarding-progress.md`          | Engineer's actual progress | No (.gitignore) | Agent      |

The template lives in the repo and evolves with the compounding engineering process.
Each engineer gets their own instance, which is never committed.

### .gitignore Entry

```
# Onboarding progress files are personal to each engineer
**/onboarding-progress.md
```

---

## Why This Pattern Matters

| Without Persistence                    | With Persistence                    |
| -------------------------------------- | ----------------------------------- |
| Agent asks "where are you?" every time | Agent knows exactly where you are   |
| Repeats completed steps                | Skips completed steps automatically |
| Engineer tracks progress manually      | Progress is automatic and visual    |
| Can't resume across conversations      | Full resumption from any point      |
| No audit trail                         | Complete record of what happened    |

---

## Design Principles

1. **Checkboxes are the primary state** — `[x]` vs `[ ]` is the only state the resume
   protocol needs. Everything else (notes, improvements) is supplementary.

2. **Notes are appended, never replaced** — when a step completes with notes, append them
   after a `—` dash on the same line. Never modify previous notes.

3. **Engineer Info is set once** — populated during the first run and never changed.
   This personalizes every subsequent phase.

4. **Improvement Suggestions survive compaction** — they accumulate across all phases
   and serve as a backlog for the compounding engineering loop.

5. **File is human-readable** — engineers can read their progress file directly.
   It's Markdown, not JSON. This matters for debugging and for the engineer's confidence.

---

## Adoption Checklist

- [ ] Create a progress template with all your phases and steps
- [ ] Add engineer info table with fields relevant to your org
- [ ] Add notes section for agent observations
- [ ] Add improvement suggestions section for compounding engineering
- [ ] Add `.gitignore` rule for the progress file
- [ ] Add resume protocol to the orchestrator agent
- [ ] Test resume by stopping mid-phase and restarting
