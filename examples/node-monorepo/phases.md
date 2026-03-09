# Example: Node.js Monorepo (NX / Turborepo)

This example shows how to customize the onboarding blueprint for a Node.js monorepo
using NX, Turborepo, or similar build systems.

---

## Stack Profile

| Aspect          | Technology                           |
| --------------- | ------------------------------------ |
| Language        | TypeScript                           |
| Runtime         | Node.js 20.x                         |
| Package Manager | Yarn / pnpm / npm                    |
| Build System    | NX / Turborepo                       |
| Frontend        | Angular / React / Vue                |
| Backend         | NestJS / Express / Fastify           |
| Infrastructure  | AWS CDK / Terraform                  |
| Testing         | Jest / Vitest / Cypress / Playwright |
| CI/CD           | GitHub Actions / GitLab CI           |

---

## Phase Customizations

### Phase 1: Prerequisites

**Version Managers:**

| Tool    | Manager           | Install Command                                   |
| ------- | ----------------- | ------------------------------------------------- |
| Node.js | nvm / fnm / volta | `nvm install $(cat .nvmrc)`                       |
| Yarn    | Corepack          | `corepack enable && corepack prepare yarn@stable` |
| pnpm    | Corepack          | `corepack enable && corepack prepare pnpm@latest` |

**Detection Commands:**

```bash
# Node.js version check
node --version                    # Expected: v20.17.0
cat .nvmrc                        # Expected: 20.17

# Package manager
yarn --version                    # or pnpm --version
corepack --version                # Corepack support check

# Build system
npx nx --version                  # NX check
npx turbo --version               # Turborepo check
```

### Phase 2: Environment Setup

```bash
# Clone and install
git clone git@github.com:org/repo.git
cd repo
nvm use                           # Uses .nvmrc
yarn install                      # or pnpm install

# Verify workspace
yarn nx show projects             # List all projects
yarn nx graph                     # Visualize dependency graph
```

**Known Issues:**

- Node.js 20.19+ forces ESM by default — breaks many CommonJS apps
- `node_modules` can be >2GB — ensure sufficient disk space
- First `yarn install` may take 5-10 minutes on cold cache

### Phase 3: Configuration

**Credential Files:**

| File                | Purpose               | Content Pattern                               |
| ------------------- | --------------------- | --------------------------------------------- |
| `.npmrc`            | Private registry auth | `//npm.pkg.github.com/:_authToken=TOKEN_HERE` |
| `.env.local`        | Local env overrides   | `DATABASE_URL=...`                            |
| `gradle.properties` | (if Java in monorepo) | `gpr.user=...`                                |

### Phase 4: Verification

```bash
# Build affected
yarn nx affected -t build,test,lint

# Build a specific project
yarn nx build project-name
yarn nx test project-name

# Serve frontend app
yarn nx serve client-app

# Serve backend app
yarn nx serve server-app
```

**Expected Verification:**

- `yarn nx affected` completes without errors
- At least one frontend app serves on `http://localhost:4200`
- At least one backend app serves on `http://localhost:3000`

### Phase 5: Orientation

**Key Directories:**

```
repo/
├── apps/
│   ├── client/       # Frontend apps (Angular/React)
│   ├── server/       # Backend apps (NestJS/Express)
│   ├── cdk/          # Infrastructure (AWS CDK)
│   └── e2e/          # E2E tests (Cypress/Playwright)
├── libs/
│   ├── client/       # Shared frontend code
│   ├── server/       # Shared backend code
│   └── typescript/   # Shared TS utilities
├── tools/            # Custom NX plugins, generators, migrations
└── nx.json           # NX configuration
```

**NX Commands to Learn:**

```bash
# List all projects
yarn nx show projects

# Show project details
yarn nx show project my-app --json

# Run affected targets
yarn nx affected -t test,build,lint

# Run a specific target
yarn nx run my-app:serve

# Visualize dependency graph
yarn nx graph
```

### Phase 12: First Feature

**Typical NX Monorepo Feature Workflow:**

1. Create Jira ticket
2. Create branch: `jira-id-kebab-description`
3. Create feature flag (LaunchDarkly)
4. Implement backend (NestJS service + controller)
5. Generate OpenAPI spec: `yarn nx run server-app:generate-openapi`
6. Implement frontend (Angular component + service)
7. Write tests: `yarn nx test my-lib`
8. Create PR with commit format: `[JIRA-ID] Description`
9. CI runs: `yarn nx affected -t test,build,lint`

---

## MCP Servers

```json
{
  "inputs": [
    {
      "id": "GITHUB_PAT",
      "description": "GitHub Personal Access Token",
      "password": true,
      "type": "promptString"
    },
    {
      "id": "JIRA_TOKEN",
      "description": "Atlassian API Token",
      "password": true,
      "type": "promptString"
    }
  ],
  "servers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "${input:GITHUB_PAT}" }
    },
    "atlassian": {
      "command": "npx",
      "args": ["-y", "@anthropic/atlassian-mcp"],
      "env": {
        "CONFLUENCE_TOKEN": "${input:JIRA_TOKEN}",
        "JIRA_TOKEN": "${input:JIRA_TOKEN}"
      }
    },
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    }
  }
}
```

---

## Timeline Estimate

| Phase        | Duration       |
| ------------ | -------------- |
| Phases 1-4   | ~1 hour        |
| Phase 5      | ~30 minutes    |
| Phase 6      | ~30 minutes    |
| Phases 7-9   | ~30 minutes    |
| Phase 10     | ~15 minutes    |
| Phase 11     | ~30 minutes    |
| Phases 12-13 | ~2-4 hours     |
| **Total**    | **~5-7 hours** |
