# Project-Specific Onboarding — Template

> **Reference for the Onboarding Agent — Phase 13.**
> CUSTOMIZE: Adapt the project discovery and onboarding flow to your repository structure.

---

## Overview

This is the final onboarding phase. By now the developer has:

- A fully configured environment (Phases 1–6)
- Familiarity with the product (Phases 10–11)
- Experience building a feature end-to-end (Phase 12)

Now it's time to get them productive on their **actual team projects**.

---

## Step 13.1 — Gather Team and Project Information

**Ask the developer:**

1. **"Which team/squad are you joining?"**
2. **"Which projects will you be working on?"**

If the developer doesn't know their projects yet, help them discover:

```bash
# Option A: Search for project ownership metadata
grep -rl "TEAM_TAG" apps/*/project.json libs/*/project.json

# Option B: List all projects, filter by naming convention
YOUR_LIST_PROJECTS_COMMAND | grep "team-prefix"

# Option C: Check a central project registry or CODEOWNERS file
cat CODEOWNERS | grep "team-name"
```

Or check with their team lead — they should have a list of projects.

---

## Step 13.2 — Onboard to Each Project

For each project the developer will work on, run through these intents in order:

| Step | Intent           | What It Does                                             |
| ---- | ---------------- | -------------------------------------------------------- |
| 1    | **Overview**     | What it does, tech stack, team, related projects         |
| 2    | **Architecture** | Request flow, components, external dependencies          |
| 3    | **Setup**        | Prerequisites, environment setup (auto-execute commands) |
| 4    | **Run**          | Get the project running locally                          |
| 5    | **Explore**      | Guided code tour: entry points, core logic, key files    |

### Per-Project Knowledge Files

Many projects have per-project documentation files (e.g., `AGENTS.md`, `README.md`, `CONTRIBUTING.md`)
that contain project-specific AI instructions and context. The agent should read these first.

### If Per-Project Docs Don't Exist

1. Note this in the progress file
2. Fall back to `README.md` and build config for basic information
3. Suggest the developer creates project documentation as a first contribution!

---

## Step 13.3 — Verify All Projects

After onboarding to all projects, run final checks:

```bash
# For each project, verify build + test + lint
YOUR_BUILD_COMMAND {project-name}
YOUR_TEST_COMMAND {project-name}
YOUR_LINT_COMMAND {project-name}
```

All three should pass for every assigned project.

---

## Step 13.4 — Wrap-Up

Once all projects are set up and running:

1. **Update the progress file** — mark all steps complete, note any issues
2. **Summarize** what was accomplished:
   - List of projects onboarded to
   - Which are running locally and on what ports
   - Any issues or missing documentation
3. **Congratulate the developer** — onboarding is complete!
4. **Point to next steps:**
   - Pick up a ticket from the team's backlog
   - Ask their team lead for a good "first real ticket"
   - Follow the Phase 12 workflow for their first contribution
