# Pattern: Product Understanding Before Code

> **Problem:** Developers who don't understand the product they're building make poor
> design decisions, misinterpret requirements, and take longer to become productive.
> Traditional onboarding focuses on code first and product second (or never).
>
> **Solution:** Guide the developer through the actual product as a user before they
> write any code. Let them see how customers interact with what they're building.

---

## How It Works

### The Principle

```
Day 1: "What does our product do?"  → Product walkthrough
Day 2: "How is it built?"          → Code tour
Day 3: "Let me build a feature."   → First feature

NOT:
Day 1: "Here's the codebase."
Day 2: "Build something."
Day 3: "What does the product actually do?" (too late)
```

### Three Approaches

| Approach                 | How                         | When                                 |
| ------------------------ | --------------------------- | ------------------------------------ |
| **Agent-guided browser** | Agent drives the browser    | Best: automated, reproducible        |
| **Shared browser tab**   | Dev navigates, agent guides | Good: credentialed, interactive      |
| **Informational only**   | Agent describes, dev reads  | Fallback: no browser tools available |

### The Walkthrough Flow

```
1. Log into the product (developer's own sandbox)
2. Explain the data model (top-level → children → details)
3. Navigate the main areas
4. Create a test resource (project, document, etc.)
5. Perform the key user workflow
6. Connect each feature to the code that powers it

"The page you just saw? That's the Angular component in apps/client/dashboard.
The data it displayed? That came from the API at apps/server/api/controllers/dashboard.
Your team owns that controller."
```

---

## The Product → Code Bridge

The walkthrough isn't just a product demo — it's explicitly connected to the codebase:

| What the User Sees     | What the Developer Builds             |
| ---------------------- | ------------------------------------- |
| Login page             | Auth service, session management      |
| Dashboard              | Dashboard component, API endpoint     |
| Data import flow       | File upload service, processing queue |
| Search results         | Search controller, index service      |
| Real-time notification | WebSocket handler, event system       |

This bridge is the key insight. Every UI element maps to code. Every user action triggers a handler.
When the developer understands this mapping, they can navigate the codebase intuitively.

---

## Sandbox / Tenant Prerequisite

Product walkthroughs require a dedicated test environment:

1. **Phase 10:** Create a sandbox/tenant for the developer
2. **Phase 11:** Walk through the product in that sandbox

This is why Phases 10 and 11 are sequential in the blueprint — you need a sandbox before
you can walk through the product.

---

## Why This Pattern Matters

| Code-First Onboarding              | Product-First Onboarding              |
| ---------------------------------- | ------------------------------------- |
| "What does AccountService do?"     | "That powers the accounts page I saw" |
| Guessing at business requirements  | Intuitive understanding of the domain |
| Building without context           | Building with customer perspective    |
| Takes weeks to "get" the product   | "Gets it" on day one                  |
| Makes isolated technical decisions | Makes product-informed decisions      |

### Case Study: Financial Data

In financial software, understanding the difference between a Trial Balance, General Ledger,
and Subledger is essential. A developer who has seen these in the UI immediately understands:

- Why the TB import is the starting point (it's the summary all reports build on)
- Why GL completeness matters (every transaction must be accounted for)
- Why column mapping exists (every client's CSV is structured differently)

No amount of code reading gives this intuition. You get it by seeing the product.

---

## Browser Agent Tools

If your VS Code environment supports browser tools, the agent can interact with web
pages directly:

| Tool                | Purpose                                        |
| ------------------- | ---------------------------------------------- |
| `openBrowserPage`   | Open a URL in the integrated browser           |
| `navigatePage`      | Navigate to a new URL                          |
| `readPage`          | Read the page content/structure                |
| `screenshotPage`    | Take a screenshot                              |
| `clickElement`      | Click on an element                            |
| `typeInPage`        | Type text into input fields                    |
| `runPlaywrightCode` | Run custom Playwright for complex interactions |

> **Note:** Browser sessions are ephemeral (no cookies). The developer may need to
> share an existing logged-in tab using "Share with Agent."

---

## Adoption Checklist

- [ ] Create a dedicated test sandbox for each developer (Phase 10)
- [ ] Write a product walkthrough doc with your product's key areas
- [ ] Map each product area to the code/services that power it
- [ ] Identify 1-2 key workflows to demonstrate (e.g., "import data", "create project")
- [ ] Prepare test data files for the walkthrough (e.g., sample CSV)
- [ ] Document the product → code bridge for each feature
- [ ] Enable browser tools in VS Code if using agent-guided approach
- [ ] Test the walkthrough end-to-end before using it with new hires
