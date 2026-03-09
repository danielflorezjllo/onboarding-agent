# Your First Feature (End-to-End) — Template

> **Reference for the Onboarding Agent — Phase 12.**
> CUSTOMIZE: Replace with your organization's demo app, tech stack, and development workflow.
>
> This phase guides a new developer through building a complete feature touching every layer:
> backend + frontend + feature flag + ticket lifecycle + PR creation.

---

## Overview

In this phase, you'll build a real end-to-end feature — typically a "Hello World" health-check page
on a demo/learning application. The feature exercises every part of the development workflow:

| Integration            | Purpose                                                |
| ---------------------- | ------------------------------------------------------ |
| **Project Management** | Create a ticket, transition it through workflow states |
| **Feature Flags**      | Create a flag to gate the new feature                  |
| **Source Control**     | Create a branch, push code, open a PR                  |

---

## Prerequisites

- Phases 1–6 completed (environment, tooling)
- Phase 10 completed (product walkthrough done)
- MCP servers connected (source control, project management, feature flags)

---

## Step 12.1 — Understand the Codebase Structure

Before writing code, understand how an application is organized in your repository.

> **CUSTOMIZE:** Describe your typical application structure.

### Directory Layout

```
apps/server/test-app/
├── [build config]             # Build configuration (Gradle, Webpack, etc.)
├── src/
│   ├── controllers/           # Request handlers
│   ├── services/              # Business logic
│   └── config/                # Application configuration
├── infrastructure/            # Cloud infrastructure (CDK, Terraform, etc.)
└── deployment/                # Deployment config (Helm, K8s, Docker, etc.)
```

### Key Layers

| Layer               | What It Does                                         |
| ------------------- | ---------------------------------------------------- |
| **API Spec**        | Source of truth for API contracts (OpenAPI, GraphQL) |
| **Code Generation** | Auto-generates interfaces/types from the spec        |
| **Controllers**     | Implement the generated interfaces                   |
| **Services**        | Business logic behind controllers                    |
| **Infrastructure**  | Cloud resources per environment                      |
| **Deployment**      | Kubernetes/container config per environment          |

### Essential Commands

```bash
# Build
YOUR_BUILD_COMMAND test-app

# Test
YOUR_TEST_COMMAND test-app

# Serve locally
YOUR_SERVE_COMMAND test-app

# Lint
YOUR_LINT_COMMAND test-app
```

---

## Step 12.2 — Create a Tracking Ticket

> **CUSTOMIZE:** Replace with your project management tool and workflow.

Before writing code, create a ticket to track your work:

```
Create a ticket in your project management tool:
  Project: YOUR_DEMO_PROJECT
  Type: Story / Task
  Title: "Add hello-world health page to test-app"
  Description: |
    As a new developer, I want to build a hello-world feature
    to learn the end-to-end development workflow.

    Acceptance Criteria:
    - New GET /api/v1/hello endpoint
    - New UI component displaying the response
    - Feature gated behind a feature flag
    - Unit tests for both layers
```

Then transition the ticket to "In Progress".

> **MCP Tip:** If your project management MCP is configured, the agent can create
> and transition the ticket automatically.

---

## Step 12.3 — Create a Feature Flag

> **CUSTOMIZE:** Replace with your feature flag platform. Skip if not applicable.

### Flag Naming Convention

Use: `{app-name}.{feature-name}` — e.g., `test-app.hello-world`

Create a boolean flag (off by default). The client will read it at runtime.

---

## Step 12.4 — Create a Git Branch

Follow your repository's branching convention:

```bash
# Convention: {ticket-id}-kebab-case-description
git checkout -b TICKET-123-hello-world-test-app
```

Or use the source control MCP to create the branch remotely and check it out.

---

## Step 12.5 — Implement Backend Changes

> **CUSTOMIZE:** Replace with your stack's specific patterns.

### Generic Pattern:

1. **Update the API spec** — add a new endpoint definition
2. **Run code generation** — generate the interface/types from the spec
3. **Create the controller/handler** — implement the generated interface
4. **Update auth configuration** — register the endpoint with your auth system
5. **Test** — run unit tests and curl the endpoint locally

### Example: REST API Endpoint

```
API Spec:
  Path: GET /api/v1/hello
  Response: { message: string, timestamp: string }

Controller:
  Implements generated interface
  Returns { message: "Hello from test-app!", timestamp: now() }

Auth:
  Register /api/v1/hello as a public endpoint (no auth required)
```

---

## Step 12.6 — Implement Frontend Changes

> **CUSTOMIZE:** Replace with your frontend stack's patterns.

### Generic Pattern:

1. **Generate/update client SDK** — if using API codegen
2. **Create the component** — new page/view consuming the API
3. **Register the route** — add the new route, gated behind the feature flag
4. **Add a navigation link** — feature-flagged link from the main page

---

## Step 12.7 — Run and Test Locally

### Start Backend

```bash
YOUR_SERVE_COMMAND test-app-server
# Server starts on http://localhost:YOUR_PORT
```

### Start Frontend

```bash
YOUR_SERVE_COMMAND test-app-client
# Client starts on http://localhost:YOUR_CLIENT_PORT
```

### Test the API

```bash
curl http://localhost:YOUR_PORT/api/v1/hello
# Expected: {"message":"Hello from test-app!","timestamp":"..."}
```

### Run Unit Tests

```bash
YOUR_TEST_COMMAND test-app-server
YOUR_TEST_COMMAND test-app-client
```

---

## Step 12.8 — Commit, Push, and Create a PR

### Commit

```bash
git add -A
git commit -m "[TICKET-123] Add hello-world health page to test-app"
```

### Push

```bash
git push -u origin TICKET-123-hello-world-test-app
```

### Create PR

```bash
# Using CLI (recommended)
gh pr create \
  --title "[TICKET-123] Add hello-world health page to test-app" \
  --body "## Summary
Adds a hello-world health page to test-app as part of developer onboarding.

## Changes
- **API**: Added GET /api/v1/hello endpoint
- **Server**: New controller implementing the endpoint
- **Client**: New component consuming the endpoint
- **Feature flag**: Gated behind test-app.hello-world

## Testing
- [ ] Server unit tests passing
- [ ] Client unit tests passing
- [ ] Manual test: curl localhost:PORT/api/v1/hello
- [ ] Manual test: Client page renders

## Ticket
[TICKET-123](https://YOUR_PM_URL/TICKET-123)" \
  --base YOUR_DEFAULT_BRANCH \
  --draft
```

---

## Step 12.9 — Update Ticket Status

Transition the ticket to "In Review" or "Code Review".

> **Note:** Some project management tools have strict workflow validators
> that automated tools (MCP) cannot satisfy. In that case, update manually.

---

## Step 12.10 — Wrap-Up

Review what the developer learned:

1. **API-first development** — spec → codegen → implementation
2. **Feature flags** — gating features for safe rollout
3. **Full-stack feature** — backend + frontend in one PR
4. **Ticket lifecycle** — ticket → branch → code → PR → review
5. **Local development** — running and testing the full stack locally
