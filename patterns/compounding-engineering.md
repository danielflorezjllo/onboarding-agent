# Pattern: Compounding Engineering

> **Problem:** Onboarding documentation goes stale. Steps break, tools update, URLs change,
> and nobody notices until the next person hits the same issue. Each onboarding repeats
> the same frustrations as the last.
>
> **Solution:** Treat every onboarding as both a consumer AND an improver of the process.
> Every engineer who goes through onboarding leaves it better than they found it.

---

## How It Works

### The Improvement Loop

```
Engineer encounters a problem
    ↓
Agent detects it (broken step, unclear instruction, missing automation)
    ↓
Agent notes it in the progress file → Improvement Suggestions section
    ↓
At the end of the phase, agent proposes the fix:
  "Step X failed because of Y. Want to fix it now?"
    ↓
If YES → engineer fixes the docs/scripts as part of their onboarding
If NO → recorded for future attention
    ↓
Next onboarding starts with the improved version
```

### What to Watch For

| Signal                               | Example                                              | Improvement Type        |
| ------------------------------------ | ---------------------------------------------------- | ----------------------- |
| Command fails                        | `nvm install` hangs on a specific OS                 | Fix the instruction     |
| Engineer asks "what does this mean?" | Unclear error message or jargon                      | Clarify the docs        |
| Agent has to work around a step      | MCP returns 403, fallback to CLI                     | Document the workaround |
| Step takes way longer than expected  | Cold start takes 3 minutes but docs don't mention it | Add a timing note       |
| Missing prerequisite                 | Step assumes Docker is installed but doesn't check   | Add detection step      |
| URL is dead                          | Documentation link returns 404                       | Update the URL          |
| Step could be automated              | Manual file editing that could be a script           | Create a script         |

### Categorizing Improvements

Use tags in the progress file to track improvement types:

- **[FIXED]** — already fixed during this onboarding
- **[NOTED]** — documented for future fixing
- **[AUTOMATED]** — turned a manual step into a script
- **[CLARIFIED]** — improved documentation clarity

---

## Why This Pattern Matters

### The Math of Compounding

| Onboarding # | Without Compounding      | With Compounding                     |
| ------------ | ------------------------ | ------------------------------------ |
| 1            | 12 issues encountered    | 12 issues → 8 fixed                  |
| 2            | 12 issues (same ones)    | 4 remaining → 3 fixed                |
| 3            | 12 issues (still)        | 1 remaining → 1 fixed                |
| 4            | 12 issues (eternal)      | 0 issues → discover 2 new edge cases |
| 5            | _(dev gives up on docs)_ | 2 edge cases → both fixed            |
| 10           | _(everyone asks Slack)_  | Smooth, 15-minute setup              |

After 10 onboardings with compounding, the process is fundamentally different from the first.

### Engineer Contribution From Day One

The engineer isn't just passively receiving information — they're making their first commit
to improve the repo. This has multiple benefits:

1. **They learn the PR workflow** — by submitting a real change
2. **They feel ownership** — they contributed something meaningful on day one
3. **They understand the codebase structure** — by editing docs and scripts
4. **The team benefits** — every subsequent hire has a smoother experience

---

## Implementation Guidelines

1. **Improvement Suggestions section in progress file** — add a structured section where
   improvements are recorded with metadata (category, severity, status).

2. **Agent should proactively suggest fixes** — don't wait for the engineer to notice.
   The agent should say: "I noticed X could be improved. Want to fix it?"

3. **Low-friction fixes first** — typos, broken URLs, and missing notes are easy wins.
   Don't propose major refactors during onboarding.

4. **Track what was fixed vs. noted** — some issues need time or expertise to fix.
   Record them and revisit later. The progress file serves as a backlog.

5. **Make the improvement PR part of onboarding** — the engineer's first PR can include
   both their demo feature AND the improvements they made. This is natural and expected.

---

## Adoption Checklist

- [ ] Add an `## Improvement Suggestions` section to your progress template
- [ ] Add categories (FIXED, NOTED, AUTOMATED, CLARIFIED) to the template
- [ ] Add compounding engineering instructions to the agent definition
- [ ] Train the agent to detect common failure patterns (command fails, unclear docs, etc.)
- [ ] Create a feedback loop: reviewed issues after each onboarding batch
- [ ] Celebrate improvements — acknowledge engineers who fix things during onboarding
