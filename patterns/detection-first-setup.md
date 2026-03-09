# Pattern: Detection-First Setup

> **Problem:** Onboarding scripts blindly install everything, even tools the developer
> already has. This wastes time, can break existing configurations, and creates conflicts.
>
> **Solution:** Always detect what's installed before acting. Only install what's missing
> or the wrong version. Report PASS/FAIL/SKIPPED for every step.

---

## How It Works

### The Detection → Action → Verify Loop

Every setup step follows this three-part pattern:

```
DETECT: Is the tool installed? What version?
    ├── Present + correct version → PASS (skip install)
    ├── Present + wrong version → ACTION (upgrade/switch)
    └── Missing → ACTION (install)

ACTION: Install or upgrade the tool

VERIFY: Confirm the tool is now at the correct version
    ├── Correct → PASS
    └── Still wrong → FAIL (log and continue)
```

### Example: Node.js

```bash
# DETECT
CURRENT=$(node --version 2>/dev/null)
EXPECTED="v20.17.0"

if [[ "$CURRENT" == "$EXPECTED" ]]; then
  echo "Node.js: PASS ($CURRENT)"
elif [[ -n "$CURRENT" ]]; then
  echo "Node.js: WRONG VERSION ($CURRENT, need $EXPECTED)"
  # ACTION
  nvm install 20.17.0
  nvm use 20.17.0
  # VERIFY
  echo "Node.js: $(node --version)"
else
  echo "Node.js: MISSING"
  # ACTION
  nvm install 20.17.0
  # VERIFY
  echo "Node.js: $(node --version)"
fi
```

### Comprehensive Verify Script

At the end of environment setup, run a single script that checks everything:

```bash
echo "=== Environment Check ==="
echo "Git:        $(git --version 2>/dev/null || echo 'MISSING')"
echo "Node:       $(node --version 2>/dev/null || echo 'MISSING')"
echo "Yarn:       $(yarn --version 2>/dev/null || echo 'MISSING')"
echo "Java:       $(java -version 2>&1 | head -1 || echo 'MISSING')"
echo "Python:     $(python3 --version 2>/dev/null || echo 'MISSING')"
echo "Docker:     $(docker --version 2>/dev/null || echo 'MISSING')"
echo "SSH:        $(ssh -T git@github.com 2>&1 | head -1)"
echo "==========================="
```

---

## Status Reporting

Every step produces one of three statuses:

| Status      | Meaning                                    | Symbol |
| ----------- | ------------------------------------------ | ------ |
| **PASS**    | Tool present and correct version           | ✅     |
| **FAIL**    | Tool missing or wrong version after action | ❌     |
| **SKIPPED** | Step not applicable for this OS/role       | ⏭️     |

### Status Banner

After verification, display a consolidated status:

```
╔══════════════════════════════════════════════════════╗
║  ENVIRONMENT STATUS                                  ║
╠══════════════════════════════════════════════════════╣
║  ✅ Git ............. v2.42.0                         ║
║  ✅ SSH ............. Connected to GitHub              ║
║  ✅ Node ............ v20.17.0                         ║
║  ✅ Yarn ............ v1.22.19                         ║
║  ✅ Java ............ OpenJDK 21                       ║
║  ❌ Docker .......... NOT RUNNING                      ║
║  ⏭️ Python .......... SKIPPED (not needed for role)    ║
║                                                       ║
║  1 issue needs attention — see notes above.           ║
╚══════════════════════════════════════════════════════╝
```

---

## Why This Pattern Matters

| Blind Installation                  | Detection-First                  |
| ----------------------------------- | -------------------------------- |
| Forces a specific version always    | Respects existing installations  |
| Breaks custom configs               | Preserves developer preferences  |
| Takes 20+ minutes every time        | Skips already-installed tools    |
| No visibility into what's installed | Clear status report              |
| Can't diagnose partial failures     | Pinpoints exactly what's missing |
| Treats every developer the same     | Adapts to what's already there   |

---

## Multi-OS Support

Detection commands vary by OS. Structure your detection to handle this:

```bash
detect_package_manager() {
  case "$OSTYPE" in
    darwin*)  echo "brew" ;;
    linux*)
      if command -v apt-get &>/dev/null; then echo "apt"
      elif command -v yum &>/dev/null; then echo "yum"
      elif command -v dnf &>/dev/null; then echo "dnf"
      fi ;;
    msys*|cygwin*) echo "choco" ;;
  esac
}

install_tool() {
  local tool=$1
  local pm=$(detect_package_manager)
  case "$pm" in
    brew)  brew install "$tool" ;;
    apt)   sudo apt-get install -y "$tool" ;;
    choco) choco install -y "$tool" ;;
  esac
}
```

---

## Adoption Checklist

- [ ] List all tools required for your environment
- [ ] Write a detection command for each tool (version check)
- [ ] Write install commands per OS for each tool
- [ ] Create a comprehensive verify script that checks everything
- [ ] Design a status banner format
- [ ] Test on a fresh machine to verify the detection → action → verify loop
- [ ] Document known version constraints with explanations (e.g., "Node 20.19+ breaks ESM")
