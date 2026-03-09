# Pattern: MCP Integration for Workflow Automation

> **Problem:** Developers switch between many tools (Jira, GitHub, LaunchDarkly, New Relic, etc.)
> during their daily workflow. Teaching each tool's UI separately is slow and disconnected.
>
> **Solution:** Integrate external tools via MCP (Model Context Protocol) servers so the AI agent
> can operate across all tools in a unified conversation. The developer learns the workflow, not
> individual tool UIs.

---

## How It Works

### MCP Architecture

```
┌─────────────────────────────────────────┐
│         AI Agent (VS Code Copilot)       │
│                                          │
│  Agent has access to tools from          │
│  all configured MCP servers:             │
│                                          │
│  • Create Jira tickets                   │
│  • Create GitHub branches and PRs        │
│  • Create feature flags                  │
│  • Query observability metrics           │
│  • Search documentation                  │
│                                          │
└────┬────────┬─────────┬─────────┬───────┘
     │        │         │         │
     ▼        ▼         ▼         ▼
┌────────┐ ┌────────┐ ┌───────┐ ┌────────┐
│ GitHub │ │ Jira   │ │ LD    │ │ NR     │
│ MCP    │ │ MCP    │ │ MCP   │ │ MCP    │
│        │ │        │ │       │ │        │
│ Repos  │ │ Boards │ │ Flags │ │ APM    │
│ PRs    │ │ Issues │ │ Rules │ │ Logs   │
│ Code   │ │ Sprints│ │       │ │ Alerts │
└────────┘ └────────┘ └───────┘ └────────┘
```

### Configuration Pattern

MCP servers are configured in a JSON file with secrets using input placeholders:

```json
{
  "inputs": [
    {
      "description": "API token for Tool X",
      "id": "TOOL_X_TOKEN",
      "password": true,
      "type": "promptString"
    }
  ],
  "servers": {
    "tool-x-mcp": {
      "command": "npx",
      "args": ["-y", "@tool-x/mcp-server"],
      "env": {
        "API_TOKEN": "${input:TOOL_X_TOKEN}"
      }
    }
  }
}
```

**Key security rule:** Never hardcode secrets. Always use `${input:SECRET_NAME}` placeholders
that prompt the developer securely at startup.

---

## Common MCP Servers

| MCP Server       | Purpose                           | Use During Onboarding                |
| ---------------- | --------------------------------- | ------------------------------------ |
| **GitHub**       | Repos, PRs, branches, code search | Phase 12: Create branch, open PR     |
| **GitLab**       | Same as GitHub for GitLab         | Same                                 |
| **Jira/Linear**  | Issues, boards, sprint management | Phase 12: Create ticket, transitions |
| **Confluence**   | Documentation, wiki pages         | Phase 9: Access validation           |
| **LaunchDarkly** | Feature flags, targeting rules    | Phase 12: Create feature flag        |
| **New Relic**    | APM, logs, errors, dashboards     | Phase 6: Verify access               |
| **Datadog**      | Same as New Relic for Datadog     | Same                                 |
| **Context7**     | Up-to-date library documentation  | All phases: Accurate library answers |

---

## Fallback Strategy

MCP servers can fail — permissions issues, network problems, API changes. Always have fallbacks:

```
MCP call fails
    ↓
Log the error and note it in the progress file
    ↓
Try CLI fallback:
  • GitHub MCP → gh CLI
  • Jira MCP → jira-cli or curl
  • LaunchDarkly MCP → manual dashboard
    ↓
If CLI also fails → instruct developer to do it manually
    ↓
Record in Improvement Suggestions
```

### Example Fallback Chain

```
Creating a PR:
  1. Try: GitHub MCP → mcp_create_pull_request
  2. Fall back: gh pr create (CLI)
  3. Fall back: Manual → "Go to github.com/org/repo/pull/new"
```

---

## Why This Pattern Matters

| Manual Tool-Switching                 | MCP Integration                            |
| ------------------------------------- | ------------------------------------------ |
| Developer learns 6+ tool UIs          | Developer learns the workflow, not the UI  |
| Context switching between tools       | Everything in one conversation             |
| Agent can't help beyond the IDE       | Agent operates across the entire toolchain |
| "Go to Jira and create a ticket"      | "I'll create the ticket for you"           |
| "Open LaunchDarkly and create a flag" | "I'll create the flag now"                 |

---

## Security Boundaries

1. **Never hardcode API keys** — always use input placeholders
2. **Never log or display tokens** — even in error messages
3. **Scope permissions minimally** — GitHub token needs `repo` and `read:org`, not admin access
4. **Document the required scopes** — for each MCP, list exactly what permissions are needed
5. **Rotate tokens periodically** — document the rotation process

---

## Adoption Checklist

- [ ] Identify the external tools your developers use daily
- [ ] Check if each tool has an MCP server available
- [ ] Create MCP configuration templates with input placeholders for secrets
- [ ] Document how to get API keys/tokens for each tool
- [ ] Test each MCP server in isolation
- [ ] Design fallback chains (MCP → CLI → manual) for each operation
- [ ] Add MCP setup to your Phase 6 reference doc
- [ ] Add MCP verification steps (server status check)
