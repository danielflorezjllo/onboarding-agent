# Product Walkthrough — Template

> **Reference for the Onboarding Agent — Phase 10.**
> CUSTOMIZE: Replace with your product's actual UI, features, and workflows.

---

## Overview

This phase provides an **interactive guided tour** of the product.
The agent uses VS Code browser tools or guides the developer through the UI manually.

**Purpose:** Give the developer firsthand experience with the product they'll be building,
so they understand the user journey from the customer's perspective.

---

## Prerequisites

1. **Phases 1–9 complete** — environment, tooling, and access set up
2. **Browser tools enabled** (optional) — for agent-guided walkthrough:
   - VS Code Settings → Search `browser enable chat tools` → Enable
   - Tools available: `openBrowserPage`, `readPage`, `screenshotPage`, `clickElement`, `typeInPage`
3. **Credentials ready** — URL, email, password for the product

> **SECURITY:** Never log, store, or display the developer's password.
> Use the shared-tab approach for credential entry when possible.

---

## Step 11.1 — Enable Browser Tools (Optional)

If using agent-guided walkthrough:

1. Open VS Code Settings
2. Search `browser enable chat tools` → Enable
3. Verify browser tools are available in the Chat Tools panel

> **If the developer prefers manual navigation:** Guide them step-by-step while they
> perform the actions in their own browser.

---

## Step 11.2 — Log In

**URL:** `https://YOUR_PRODUCT_URL/{tenant}/login`

1. Navigate to the login URL
2. Enter credentials
3. Wait for redirect to main application

---

## Step 11.3 — Explore Main Navigation

> **CUSTOMIZE:** Describe your product's main navigation structure.

After login, the developer lands on the main page. Explain:

1. **Top navigation** — main sections of the application
2. **Sidebar** — secondary navigation, settings, tools
3. **Key concepts** — explain the data model (e.g., "Projects contain Tasks which have Assignees")

**Key concept to explain:**

> "A [top-level entity] is the container. Inside it, you have [child entities].
> Each [child entity] can have [grandchild entities] created under different [categories]."

---

## Step 11.4 — Explore Core Features

> **CUSTOMIZE:** Walk through the features your product offers.

Navigate to the primary feature area. Explain:

- What each section does
- How users interact with it
- How it relates to the code the developer will write

---

## Step 11.5 — Create a Test Resource

> **CUSTOMIZE:** Guide creation of a test project/document/entity.

Create something in the product so the developer sees the full creation flow:

1. Click the "Create" / "New" button
2. Fill in required fields
3. Save and observe the result

---

## Step 11.6 — Explore Features Relevant to Team

> **CUSTOMIZE:** Based on the developer's team, focus on specific features.

---

## Step 11.7 — Understanding Core Data Types

> **CUSTOMIZE:** Explain the key data types in your product.

| Data Type  | What It Is                 | Format |
| ---------- | -------------------------- | ------ |
| **Type A** | Description of data type A | JSON   |
| **Type B** | Description of data type B | CSV    |
| **Type C** | Description of data type C | XML    |

---

## Step 11.8 — Perform a Key Workflow

> **CUSTOMIZE:** Guide the developer through the most important user workflow.

---

## Step 11.9 — Wrap-Up

After the walkthrough, summarize:

1. **What the developer experienced** — the core user journey
2. **How it maps to the codebase** — which apps/services power each feature
3. **Where their team fits in** — which features their team owns
4. **Developer perspective** — how they'll interact with these features in code

> "Now you've seen the product from the customer's perspective. As a developer,
> you'll be building these features. Your team owns [specific area], which powers
> the [specific user workflow] you just walked through."
