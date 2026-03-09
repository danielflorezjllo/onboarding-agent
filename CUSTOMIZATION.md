# Customization Guide

Step-by-step instructions for adapting this blueprint to your organization.

---

## Overview

Every file in this blueprint contains `<!-- CUSTOMIZE: ... -->` markers that indicate
what needs to change for your organization. This guide walks through each file systematically.

**Estimated customization time:** 2-4 hours for a thorough adaptation.

---

## Step 1: Orchestrator Agent

**File:** `.github/agents/onboarding.agent.md`

### What to customize:

| Section         | What to Change                           | Example                            |
| --------------- | ---------------------------------------- | ---------------------------------- |
| Welcome Banner  | Company name, repo name                  | "Welcome to Acme Engineering"      |
| Phase Map       | Add/remove phases for your org           | Remove Phase 10 if no tenant setup |
| Sub-Agent Types | Map phases to your available agent types | Which phases need terminal access  |
| Key Constraints | Your specific security rules             | What files to never read           |

### Tips:

- Start with all 13 phases. Remove phases only if they truly don't apply.
- The phase order is deliberate — environment before product, product before code.
- Keep the orchestrator thin. Details go in reference docs, not here.

---

## Step 2: Progress Template

**File:** `.github/agents/onboarding-references/ONBOARDING-PROGRESS.template.md`

### What to customize:

| Section           | What to Change              | Example                                    |
| ----------------- | --------------------------- | ------------------------------------------ |
| Engineer Info     | Fields relevant to your org | Add "Squad", remove "Region"               |
| Phase Names       | Match your phase list       | Rename "Tenant Setup" to "Dev Environment" |
| Steps             | Specific steps per phase    | Add Docker Compose steps to Phase 2        |
| Improvement Areas | Categories for your org     | "CI/CD", "Local Dev", "Testing"            |

### Tips:

- Each step should be verifiable — the agent needs to know when it passed or failed.
- Keep step descriptions short (one line). Details live in reference docs.
- Add at least one step per phase, even for informational phases.

---

## Step 3: Environment Setup Skill

**File:** `skills/environment-setup/SKILL.md`

### What to customize:

| Section             | What to Change                   | Example                       |
| ------------------- | -------------------------------- | ----------------------------- |
| Prerequisites Table | Your required tools and versions | Node 22, Python 3.12, Go 1.22 |
| Version Managers    | Your preferred version managers  | fnm instead of nvm            |
| Package Manager     | Your package manager setup       | pnpm instead of yarn          |
| Build Commands      | Your build/test/serve commands   | `gradle build`, `make test`   |
| Credential Setup    | Your private registry config     | `.npmrc`, `gradle.properties` |
| MCP Setup           | Your MCP server list             | GitHub, Linear, PagerDuty     |

### Tips:

- The detection-first approach applies to every tool. Write detect → install → verify
  for each prerequisite.
- Document version constraints with explanations ("Node 20.19+ breaks ESM").
- The verify script should check everything in one run.

---

## Step 4: Reference Documents

Each document in `.github/agents/onboarding-references/` needs to be filled with
your organization's specifics.

### TOOL-ACCESS.template.md

| What to Fill In        | How to Find It                                |
| ---------------------- | --------------------------------------------- |
| Tool list              | Ask IT: "What tools does a new engineer get?" |
| Access request process | Check HR documentation or IT wiki             |
| Verification commands  | Test each tool access yourself                |

### TEAMS-CHANNELS.template.md

| What to Fill In      | How to Find It                        |
| -------------------- | ------------------------------------- |
| Slack/Teams channels | Check your team's communication norms |
| On-call channels     | Ask SRE or platform team              |
| Meeting cadences     | Check team calendar                   |

### PRODUCT-WALKTHROUGH.template.md

| What to Fill In        | How to Find It                        |
| ---------------------- | ------------------------------------- |
| Product URL            | Your staging/dev environment URL      |
| Key areas to show      | Talk to PM — what's the "aha moment"? |
| Test data              | Prepare a demo dataset                |
| Product → Code mapping | Trace a feature from UI to backend    |

### FIRST-FEATURE.template.md

| What to Fill In          | How to Find It                  |
| ------------------------ | ------------------------------- |
| Feature flag system      | LaunchDarkly, Unleash, custom?  |
| Branch naming convention | Check CONTRIBUTING.md           |
| PR process               | Check existing PRs for patterns |
| CI/CD pipeline           | Check your CI configuration     |
| Code generation steps    | OpenAPI codegen, protobuf, etc. |

### TENANT-SETUP.template.md

| What to Fill In                 | How to Find It              |
| ------------------------------- | --------------------------- |
| How to create test environments | Ask platform team           |
| CLI or API for provisioning     | Check internal tooling docs |
| What parameters are needed      | Try the process yourself    |

### DEPLOYMENT-AND-ENVIRONMENTS.template.md

| What to Fill In         | How to Find It                             |
| ----------------------- | ------------------------------------------ |
| Environment tiers       | dev → staging → production (or your model) |
| Deployment mechanism    | GitOps, CI/CD, manual?                     |
| Region/cluster topology | Check infrastructure docs                  |

### PROJECT-ONBOARDING.template.md

| What to Fill In         | How to Find It                           |
| ----------------------- | ---------------------------------------- |
| Discovery command       | How to list all projects in your repo    |
| Project metadata format | How AGENTS.md or README.md is structured |
| Onboarding sequence     | What a new team member needs to know     |

---

## Step 5: Stack-Specific Configuration

Check the `examples/` directory for your stack:

- `examples/node-monorepo/` — Node.js/TypeScript monorepo
- `examples/python-monorepo/` — Python monorepo
- `examples/java-enterprise/` — Java/Spring Boot

Copy the relevant phase customizations into your reference docs.

---

## Step 6: Security Configuration

Review all files for security boundaries:

- [ ] All credential files listed in `.gitignore`
- [ ] Progress file is gitignored (`**/onboarding-progress.md`)
- [ ] MCP configs use `${input:...}` placeholders (never hardcoded secrets)
- [ ] Agent constraints include "never read credential files"
- [ ] Token scopes are minimal
- [ ] SSO preferred over static credentials

---

## Step 7: Test the Complete Flow

Run through the entire onboarding yourself:

```bash
# 1. Start fresh (simulate a new developer)
#    Open VS Code, activate the onboarding agent

# 2. Run through all 13 phases
#    Note every issue, broken step, unclear instruction

# 3. Fix everything you found
#    This is compounding engineering — your first iteration

# 4. Run it again (or have a colleague run it)
#    The second run should be smoother

# 5. Repeat until it's clean
```

---

## Common Customization Scenarios

### "We don't use feature flags"

Remove the feature flag step from Phase 12 in `FIRST-FEATURE.template.md`.
Update the progress template to remove that step checkbox.

### "We use GitLab, not GitHub"

Replace GitHub references throughout:

- MCP server: `@modelcontextprotocol/server-gitlab` instead of GitHub
- SSH test: `ssh -T git@gitlab.com`
- CLI: `glab` instead of `gh`

### "We're a small team (< 10 engineers)"

Simplify:

- Merge Phases 7-9 into one "Team & Tools" phase
- Skip Phase 10 if everyone shares one environment
- Simplify the progress template (fewer steps)

### "We onboard to many repositories"

Create a shared base blueprint and per-repo reference docs:

- Base blueprint in a shared repo (patterns, agent, skill)
- Reference docs in each product repo
- Progress file per repo

### "We don't have MCP support yet"

Replace MCP steps with CLI equivalents:

- `gh` for GitHub operations
- `jira-cli` or `curl` for Jira
- Manual browser steps for tools without CLIs

---

## Validation Checklist

After customization, verify:

- [ ] All `<!-- CUSTOMIZE: ... -->` markers have been addressed
- [ ] Agent can start and create a progress file from template
- [ ] Phase 1-4 (setup) can complete on a fresh machine
- [ ] Reference docs contain your org's actual information
- [ ] Security boundaries are enforced (run and check outputs for credential leaks)
- [ ] The first feature workflow matches your actual PR process
- [ ] At least one colleague has tested the full flow
