# Onboarding Agent Blueprint

An open blueprint for building AI-powered developer onboarding systems that compound
in quality with every use.

---

## What Is This?

This repository contains a complete, stack-agnostic blueprint for creating an AI onboarding
agent that takes a new developer from "just cloned the repo" to "shipped my first feature"
— guided entirely by an AI agent inside their IDE.

It was extracted from a production system at [Caseware](https://www.caseware.com) that
onboards engineers into a large TypeScript/Java monorepo with 100+ applications.

**This is not a library or a framework.** It's a set of files you copy into your
repository and customize for your stack, tools, and organization.

---

## Quick Start

### 1. Copy the blueprint into your repo

```
cp -r .github/agents/ your-repo/.github/agents/
cp -r skills/ your-repo/skills/
```

### 2. Customize the CUSTOMIZE markers

Every file contains `<!-- CUSTOMIZE: ... -->` markers. Search for them and replace with
your organization's specifics:

```bash
grep -rn "CUSTOMIZE" .github/ skills/
```

### 3. Fill in your reference documents

Edit each template in `.github/agents/onboarding-references/` with your organization's:

- Tool list and access procedures
- Team channels and communication norms
- Product walkthrough steps
- Deployment model and environments
- First feature workflow

### 4. Add the progress template to .gitignore

```bash
echo "**/onboarding-progress.md" >> .gitignore
```

### 5. Test it

Open VS Code with the Copilot agent, start the onboarding agent, and run through
the process yourself. Fix anything that breaks (that's compounding engineering!).

---

## Repository Structure

```
onboarding-agent/
├── README.md                      ← You are here
├── ARCHITECTURE.md                ← System design and how patterns connect
├── CUSTOMIZATION.md               ← Step-by-step adaptation guide
│
├── .github/agents/
│   ├── onboarding.agent.md        ← Main orchestrator agent
│   └── onboarding-references/
│       ├── ONBOARDING-PROGRESS.template.md
│       ├── TOOL-ACCESS.template.md
│       ├── TEAMS-CHANNELS.template.md
│       ├── PRODUCT-WALKTHROUGH.template.md
│       ├── FIRST-FEATURE.template.md
│       ├── TENANT-SETUP.template.md
│       ├── DEPLOYMENT-AND-ENVIRONMENTS.template.md
│       └── PROJECT-ONBOARDING.template.md
│
├── skills/
│   └── environment-setup/
│       └── SKILL.md               ← Comprehensive environment setup skill
│
├── patterns/                      ← The intellectual core
│   ├── context-compaction.md      ← Managing AI context windows
│   ├── compounding-engineering.md ← Self-improving onboarding loop
│   ├── orchestrator-delegation.md ← Agent-to-subagent architecture
│   ├── progress-persistence.md    ← Resumable progress tracking
│   ├── detection-first-setup.md   ← Detect-before-install approach
│   ├── mcp-integration.md         ← External tool integration
│   ├── product-understanding.md   ← Product before code
│   └── security-boundaries.md     ← Credential safety
│
└── examples/                      ← Stack-specific configurations
    ├── node-monorepo/phases.md
    ├── python-monorepo/phases.md
    └── java-enterprise/phases.md
```

---

## Core Patterns

This blueprint is built on **8 patterns** that work together. Each pattern is
documented in detail in the `patterns/` directory.

| #   | Pattern                                                        | What It Solves                                           |
| --- | -------------------------------------------------------------- | -------------------------------------------------------- |
| 1   | [Context Compaction](patterns/context-compaction.md)           | AI context windows are finite — compact after each phase |
| 2   | [Compounding Engineering](patterns/compounding-engineering.md) | Onboarding docs go stale — every hire improves them      |
| 3   | [Orchestrator Delegation](patterns/orchestrator-delegation.md) | One agent can't do it all — delegate to sub-agents       |
| 4   | [Progress Persistence](patterns/progress-persistence.md)       | Conversations end — persist state to resume anywhere     |
| 5   | [Detection-First Setup](patterns/detection-first-setup.md)     | Don't reinstall what exists — detect first               |
| 6   | [MCP Integration](patterns/mcp-integration.md)                 | Developers use many tools — integrate them all via MCP   |
| 7   | [Product Understanding](patterns/product-understanding.md)     | Code-first is wrong — product first, code second         |
| 8   | [Security Boundaries](patterns/security-boundaries.md)         | Agents see credentials — never log or expose them        |

---

## The 13 Phases

The onboarding follows a deliberate progression:

| Phase | Name                | What Happens                                   |
| ----- | ------------------- | ---------------------------------------------- |
| 1     | Prerequisites       | Detect and install required tools              |
| 2     | Environment Setup   | Clone repo, install dependencies               |
| 3     | Repository Config   | Set up credentials and local config            |
| 4     | Verification        | Build, test, lint — prove it works             |
| 5     | Orientation         | Understand the repo structure and key commands |
| 6     | Developer Tooling   | Configure MCP servers and productivity tools   |
| 7     | Communication       | Join team channels, meet the team              |
| 8     | HR & Admin          | Complete administrative onboarding             |
| 9     | Access Validation   | Verify access to all required tools            |
| 10    | Tenant Setup        | Create a dedicated test sandbox                |
| 11    | Product Walkthrough | Explore the product as a user                  |
| 12    | First Feature       | Build an end-to-end feature with guidance      |
| 13    | Project Onboarding  | Deep-dive into specific team projects          |

---

## Who Is This For?

- **Engineering leads** who want to reduce onboarding time from weeks to hours
- **Platform teams** building internal developer experience tooling
- **Companies >20 engineers** where onboarding friction is a real cost
- **AI agent builders** looking for production-tested patterns

---

## Prerequisites

- VS Code with GitHub Copilot (or compatible AI agent)
- MCP server support in your IDE
- A monorepo or similar codebase structure

---

## License

This blueprint is open for adoption and modification. Attribution appreciated.

---

## Credits

Extracted from the Caseware developer onboarding system.
Patterns documented by analyzing a production 13-phase AI-guided onboarding pipeline.
