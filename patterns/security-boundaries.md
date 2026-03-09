# Pattern: Security Boundaries

> **Problem:** Onboarding necessarily involves sensitive operations — configuring credentials,
> accessing cloud accounts, setting up API tokens. An AI agent helping with this must have
> strict security boundaries to prevent credential exposure.
>
> **Solution:** Define explicit security rules that the agent follows unconditionally.
> No credential is ever logged, displayed, committed, or stored in plain text.

---

## Security Rules

### 1. Never Log or Display Credentials

The agent must never:

- Print, log, or display API keys, tokens, passwords, or secrets
- Include credentials in code comments, commit messages, or PR descriptions
- Echo credential file contents (`.env`, `.npmrc`, `gradle.properties`)
- Show credentials in status banners or verification outputs

**Even in error messages.** If an API call fails, log the error type, not the token.

### 2. Use Input Placeholders for MCP Secrets

MCP configurations should always use dynamic placeholders:

```json
// ✅ CORRECT — secret prompted at runtime
"env": {
  "API_TOKEN": "${input:MY_SERVICE_TOKEN}"
}

// ❌ WRONG — secret hardcoded
"env": {
  "API_TOKEN": "ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

### 3. Credential Files Are Never Committed

Progress files, credential files, and personal configuration files must be gitignored:

```gitignore
# Onboarding progress (personal to each engineer)
**/onboarding-progress.md

# Credential files
.env
.env.*
.npmrc
*.pem
*.key
credentials.json

# MCP secrets
.vscode/mcp.json  # if it contains interpolated secrets
```

### 4. Minimal Token Scopes

When guiding developers to create API tokens, always specify the minimum required scopes:

| Tool           | Minimum Scopes                       |
| -------------- | ------------------------------------ |
| GitHub         | `repo`, `read:org`                   |
| GitLab         | `api`, `read_repository`             |
| Jira/Atlassian | `read:jira-work`, `write:jira-work`  |
| LaunchDarkly   | `reader` (writer if creating flags)  |
| New Relic      | `User` key type (not Ingest/License) |
| AWS            | SSO-based (never static access keys) |

### 5. SSO Over Static Credentials

Prefer SSO authentication over static credentials wherever possible:

```
✅ AWS SSO → aws configure sso
✅ GitHub SSO → gh auth login
✅ Atlassian SSO → browser-based OAuth

❌ Static AWS access keys
❌ Hardcoded API tokens in scripts
❌ Shared credentials across developers
```

### 6. Engineer Enters Their Own Secrets

For steps that require credential input (e.g., creating `.npmrc`):

```
DO: Show the file structure with TOKEN_HERE placeholder
DO: Ask the developer to replace it themselves
DO: Verify the file exists without reading its contents

DON'T: Ask the developer to paste their token into the chat
DON'T: Read the credential file to verify its contents
DON'T: Include the token in any command output
```

---

## Verification Without Exposure

Verify that credentials are configured without reading them:

```bash
# ✅ Check file exists and has expected patterns
test -f ~/.npmrc && grep -q "registry" ~/.npmrc && echo "OK" || echo "MISSING"

# ✅ Test credentials work by making an authenticated request
npm whoami --registry https://npm.pkg.github.com 2>/dev/null && echo "OK" || echo "FAIL"

# ❌ Don't do this
cat ~/.npmrc            # Exposes the token
echo "Token is $TOKEN"  # Displays the secret
```

---

## Progress File Security

The progress file is gitignored and personal, but it should still not contain secrets:

```markdown
## Phase 3: Repository Configuration

- [x] 3.1 Configure credentials — npmrc and gradle properties present ← OK
- [x] 3.1 Configure credentials — token is ghp_abc123xxxx ← NOT OK
```

---

## Why This Pattern Matters

| Without Security Boundaries      | With Security Boundaries           |
| -------------------------------- | ---------------------------------- |
| Agent accidentally logs a PAT    | Credentials never appear in output |
| Token committed to progress file | Progress file only records status  |
| MCP config has hardcoded keys    | MCP config uses input placeholders |
| Any chat history exposes secrets | Chat history is safe to share      |
| One leaked token → org-wide risk | Defense in depth at every layer    |

---

## Adoption Checklist

- [ ] Add "never log credentials" rule to your agent definition
- [ ] Use `${input:...}` placeholders in all MCP configurations
- [ ] Add credential files to `.gitignore`
- [ ] Specify minimum token scopes for each tool in your docs
- [ ] Prefer SSO over static credentials wherever possible
- [ ] Test: run a full onboarding and search all outputs for credential patterns
- [ ] Add verification commands that check credential status without reading values
