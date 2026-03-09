---
name: environment-setup
description: "Generic developer environment setup skill. Takes a new developer from 'just cloned the repo' to a fully working local environment. Customize the phases, tools, and versions for your organization."
inputs:
  optional:
    - os (text) # macos | windows | linux (auto-detected if not specified)
    - role (text) # frontend | backend | fullstack | infra | data
    - team (text) # team/squad name if known
outputs:
  - Fully configured local development environment
  - Verified tool installations
  - Configured credentials and access
  - Working repository with passing builds
  - Personalized next-steps based on role/team
---

# Environment Setup Skill — Blueprint

> **Purpose:** Get any new developer from "just cloned the repo" to a fully working local
> environment through an interactive, guided setup experience.
>
> **CUSTOMIZE THIS:** Replace placeholder values (`YOUR_*`) with your organization's specifics.
> Remove phases or steps that don't apply. Add steps unique to your stack.

---

## Kickoff Message

**MANDATORY:** Display this banner as the very first output before anything else.

```
Welcome to [YOUR ORGANIZATION]!

  I'm your onboarding assistant. I'll help you set up your
  development environment step by step.

  This process covers:
    Phase 1  → Prerequisites (Git, SSH, Source Control)
    Phase 2  → Environment Setup (Runtime, Package Manager, Dependencies)
    Phase 3  → Repository Configuration (Credentials, Dependencies)
    Phase 4  → Verification (Build, Test, Lint)
    Phase 5  → Orientation (Structure, Build System, Your Team)
    Phase 6  → Developer Tooling (CLIs, MCP Servers)

  Let's get started!
```

Then ask:

1. What is your name?
2. What OS are you on? (auto-detect if possible using `uname` or `$env:OS`)
3. What role are you joining as? (frontend / backend / fullstack / infra / data)
4. Do you know your team/squad name? (optional)

---

## Phase 1: Prerequisites

### 1.1 Detect OS

```bash
# macOS
if [[ "$OSTYPE" == "darwin"* ]]; then OS="macos"; fi

# Linux
if [[ "$OSTYPE" == "linux-gnu"* ]]; then OS="linux"; fi

# Windows (PowerShell)
# if ($env:OS -eq "Windows_NT") { $OS = "windows" }
```

### 1.2 Check Git

```bash
git --version
```

**Expected:** `git version YOUR_MINIMUM_VERSION+`

**If missing or outdated:**

- **macOS:** `brew install git`
- **Linux:** `sudo apt-get install git` or `sudo yum install git`
- **Windows:** Download from https://git-scm.com/download/win

### 1.3 Check SSH Keys

```bash
ls -la ~/.ssh/id_ed25519.pub 2>/dev/null || ls -la ~/.ssh/id_rsa.pub 2>/dev/null
```

**If no SSH key:**

1. Generate a new key:
   ```bash
   ssh-keygen -t ed25519 -C "DEVELOPER_EMAIL@YOUR_DOMAIN.com"
   ```
2. Start SSH agent and add key:
   ```bash
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_ed25519
   ```
3. **(Optional) Configure Git commit signing:**
   ```bash
   git config --global gpg.format ssh
   git config --global user.signingkey ~/.ssh/id_ed25519.pub
   git config --global commit.gpgsign true
   ```
4. Copy public key and add to your source control platform:
   - **macOS:** `pbcopy < ~/.ssh/id_ed25519.pub`
   - **Linux:** `xclip -sel clip < ~/.ssh/id_ed25519.pub`
   - **Windows:** `clip < ~/.ssh/id_ed25519.pub`

### 1.4 Test SSH Connection

```bash
# GitHub
ssh -T git@github.com

# GitLab
ssh -T git@gitlab.com

# Bitbucket
ssh -T git@bitbucket.org
```

**Expected:** Successful authentication message.

### 1.5 Configure Git Identity

```bash
git config --global user.name "First Last"
git config --global user.email "first.last@YOUR_DOMAIN.com"
```

### 1.6 Email/Notification Routing (Optional)

> **CUSTOMIZE:** Add instructions for routing notifications to work email if your
> source control platform supports custom routing (e.g., GitHub org email routing).

---

## Phase 2: Environment Setup

### 2.1 Decision: Automated vs Manual

> **CUSTOMIZE:** If you have a setup script, reference it here.

```
The repository includes an automated setup script that installs all prerequisites.

Would you like to:
  (A) Run the automated setup script (recommended)
  (B) Set up manually (if you have specific version requirements)
```

**Automated setup (if available):**

```bash
# macOS / Linux
bash tools/setup.sh

# Windows
powershell -ExecutionPolicy Bypass -File tools/setup.ps1
```

### 2.2 Install Version Manager

> **CUSTOMIZE:** Pick the version managers relevant to your stack.

| Runtime | Version Manager | Install Command (macOS)                                                 |
| ------- | --------------- | ----------------------------------------------------------------------- |
| Node.js | nvm             | `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh \| bash` |
| Python  | pyenv           | `brew install pyenv`                                                    |
| Java    | SDKMAN          | `curl -s "https://get.sdkman.io" \| bash`                               |
| Ruby    | rbenv           | `brew install rbenv`                                                    |
| Go      | (built-in)      | `brew install go`                                                       |
| Rust    | rustup          | `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \| sh`      |

### 2.3 Install Primary Runtime

> **CUSTOMIZE:** Specify your exact version and why it's pinned.

```bash
# Example: Node.js
nvm install YOUR_NODE_VERSION
nvm use YOUR_NODE_VERSION
nvm alias default YOUR_NODE_VERSION

# Example: Python
pyenv install YOUR_PYTHON_VERSION
pyenv global YOUR_PYTHON_VERSION

# Example: Java
sdk install java YOUR_JAVA_VERSION
```

> **CRITICAL VERSION NOTE:** Document any version restrictions here.
> Example: "Node.js 20.19+ forces ESM by default which breaks our CommonJS codebase. Only use 20.17.0."

### 2.4 Install Package Manager

```bash
# npm (comes with Node)
# yarn
npm install -g yarn@YOUR_YARN_VERSION

# pnpm
npm install -g pnpm@YOUR_PNPM_VERSION

# pip (comes with Python)
# gradle / maven (comes with SDKMAN Java)
```

### 2.5 Install Secondary Runtimes (If Polyglot)

> **CUSTOMIZE:** If your repo has multiple languages, list them here.

### 2.6 Install Native/System Dependencies

> **CUSTOMIZE:** List any native dependencies your projects need.

```bash
# macOS example (for node-canvas, sharp, etc.)
brew install pkg-config cairo pango libpng jpeg giflib librsvg pixman

# Linux example
sudo apt-get install build-essential libcairo2-dev libpango1.0-dev libjpeg-dev

# Windows
# Usually handled by npm/yarn postinstall scripts
```

### 2.7 Install Build Tools

```bash
# node-gyp (for native Node.js addons)
npm install -g node-gyp

# Python setuptools
pip3 install setuptools

# Make/CMake (if needed)
# brew install cmake
```

### 2.8 Verify All Tools

> **Pattern: Detection-First.** Always check what's installed before acting.

```bash
echo "=== Environment Check ==="
echo "Git:        $(git --version 2>/dev/null || echo 'MISSING')"
echo "Runtime:    $(node --version 2>/dev/null || echo 'MISSING')"
echo "Pkg Mgr:    $(yarn --version 2>/dev/null || echo 'MISSING')"
echo "SSH:        $(ssh -T git@github.com 2>&1 | head -1)"
echo "==========================="
```

**All items must show versions, not 'MISSING'.**

---

## Phase 3: Repository Configuration

### 3.1 Configure Package Registry Credentials

> **CUSTOMIZE:** Replace with your registry and credential setup.

```bash
# Check if credentials exist
test -f ~/.npmrc && grep -q "YOUR_REGISTRY" ~/.npmrc && echo "OK" || echo "MISSING"
```

If missing, the developer needs a **Personal Access Token** from your registry:

1. Create a token with appropriate scopes
2. Configure the credential file

**SECURITY:** Never commit or log the actual token value.

### 3.2 Install Dependencies

```bash
cd <repo-root>
yarn install  # or npm install, pnpm install, etc.
```

**Expected duration:** 5-15 minutes on first run.

### 3.3 Build Foundational Projects

> **CUSTOMIZE:** Some monorepos require building shared tooling first.

```bash
# Example: NX monorepo
yarn nx build tools

# Example: Gradle multi-project
./gradlew :tools:build
```

### 3.4 Configure Local Development

> **CUSTOMIZE:** Many repos have a local config file for developer overrides.

```bash
cp local-development.example.js local-development.js
```

### 3.5 Reset Build Daemon

```bash
# NX
yarn nx reset

# Gradle
./gradlew --stop

# Turborepo
npx turbo daemon clean
```

---

## Phase 4: Verification

### 4.1 Verify Build System

```bash
# NX
yarn nx show projects | head -20

# Turborepo
npx turbo ls

# Gradle
./gradlew projects
```

> **Note:** First command after a fresh install may trigger a cold-start that builds the project
> graph. This can take minutes on large monorepos. This is normal.

### 4.2 Build a Known-Good Project

```bash
# Pick a small, stable project for the smoke test
yarn nx build YOUR_SMOKE_TEST_PROJECT
```

### 4.3 Run a Lint Check

```bash
yarn nx lint YOUR_SMOKE_TEST_PROJECT
```

> **Document known lint failures** that exist on the default branch so new engineers
> don't think their setup is broken.

### 4.4 Check Formatting

```bash
# Prettier
yarn nx format:check --all | head -10

# Black (Python)
black --check .
```

### 4.5 Report Status

```
╔══════════════════════════════════════════════════════════════╗
║  ONBOARDING STATUS                                          ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  ✅ Git ............. v{version}                              ║
║  ✅ SSH ............. Connected                               ║
║  ✅ Runtime ......... v{version}                              ║
║  ✅ Pkg Manager ..... v{version}                              ║
║  ✅ Credentials ..... Configured                              ║
║  ✅ Dependencies .... Installed                               ║
║  ✅ Build System .... Projects listing works                  ║
║  ✅ Smoke Test ...... Build passed                            ║
║                                                              ║
║  Your environment is ready!                                  ║
║                                                              ║
╚══════════════════════════════════════════════════════════════╝
```

---

## Phase 5: Orientation

### 5.1 Repository Structure

> **CUSTOMIZE:** Replace with your actual directory structure.

```
📁 KEY DIRECTORIES
──────────────────
apps/           → Applications (client, server, mobile, etc.)
libs/           → Shared libraries
tools/          → Build scripts, generators, migrations
docs/           → Documentation
scripts/        → Utility scripts

🔧 ESSENTIAL COMMANDS
─────────────────────
<build command>       Build a project
<test command>        Run unit tests
<lint command>        Lint a project
<serve command>       Start dev server
<list command>        List all projects

🌿 BRANCHING
─────────────
Default branch: YOUR_DEFAULT_BRANCH
Branch format:  YOUR_BRANCH_FORMAT
Commit format:  YOUR_COMMIT_FORMAT
```

### 5.2 Role-Based Guidance

Present different areas based on the developer's role:

- **Frontend:** Client apps, shared UI libs, component patterns, dev server commands
- **Backend:** Server apps, shared backend libs, API patterns, database access
- **Fullstack:** Both above + API contracts between layers
- **Infrastructure:** CDK/Terraform/Helm, CI/CD config, Kubernetes
- **Data:** Data pipelines, notebooks, Python libraries

### 5.3 IDE Configuration

> **CUSTOMIZE:** List recommended extensions and settings.

### 5.4 VPN / Network Access

> **CUSTOMIZE:** Add VPN or network access instructions if needed.

### 5.5 AI Tools Orientation

```
🤖 AI-ASSISTED DEVELOPMENT
───────────────────────────
This repository supports AI-powered development:

• Copilot — code completion and chat
• Skills — pre-built workflows for common tasks
• Agents — specialized assistants for domains
• MCP Servers — external tool integration

Each project may have documentation files with
AI-specific instructions for that project.
```

### 5.6 Deployment Model & Environments

> **CUSTOMIZE:** Replace with your deployment model, environments, and regions.
> Reference the `DEPLOYMENT-AND-ENVIRONMENTS.md` template.

### 5.7 Next Steps

```
🎯 YOUR NEXT STEPS
───────────────────
1. Configure local-development settings for your projects
2. Ask your team lead which projects to focus on
3. Set up your IDE
4. Join the relevant communication channels
5. Start the product walkthrough (Phase 11)
```

---

## Phase 6: Developer Tooling & MCPs

### 6.1 Source Control CLI

> **CUSTOMIZE:** Pick your platform.

```bash
# GitHub CLI
brew install gh
gh auth login

# GitLab CLI
brew install glab
glab auth login
```

### 6.2 Cloud CLI

> **CUSTOMIZE:** Pick your cloud provider.

```bash
# AWS
brew install awscli
aws configure sso

# GCP
brew install --cask google-cloud-sdk
gcloud init

# Azure
brew install azure-cli
az login
```

### 6.3 MCP Configuration

> **CUSTOMIZE:** Add MCP server configurations relevant to your stack.
> MCP servers extend AI assistants with access to external systems.

The MCP configuration lives at:

- **VS Code (macOS):** `~/Library/Application Support/Code/User/mcp.json`
- **VS Code (Windows):** `%APPDATA%\Code\User\mcp.json`
- **Workspace-level:** `.vscode/mcp.json` in the repo root

Base structure:

```json
{
  "inputs": [],
  "servers": {}
}
```

### 6.4–6.8 MCP Servers

> **CUSTOMIZE:** Add the MCP servers your org uses. Common ones:
>
> - **Context7** — up-to-date library documentation
> - **GitHub/GitLab MCP** — source control integration
> - **New Relic/Datadog MCP** — observability
> - **Atlassian/Linear MCP** — project management
> - **LaunchDarkly MCP** — feature flags
>
> For each MCP server, document:
> 1. What it does
> 2. The mcp.json server configuration
> 3. The mcp.json input configuration (for secrets)
> 4. How to get the API key/token
> 5. Any prerequisites (Docker, uvx, etc.)

**SECURITY:** Always use `${input:SECRET_NAME}` placeholders in MCP configs — never hardcode secrets.

### 6.9 Verify MCPs

After configuring all MCP servers:

1. Reload VS Code: `Cmd+Shift+P` → `Developer: Reload Window`
2. Check MCP status: `Cmd+Shift+P` → `MCP: List Servers`
3. Each server should show as **connected** or **ready**

### 6.10 Verify All Tooling

```bash
echo "=== Developer Tooling Check ==="
echo "Git CLI:    $(gh --version 2>/dev/null | head -1 || echo 'MISSING')"
echo "Cloud CLI:  $(aws --version 2>/dev/null || echo 'MISSING')"
echo "Docker:     $(docker --version 2>/dev/null || echo 'MISSING')"
echo "================================"
```
