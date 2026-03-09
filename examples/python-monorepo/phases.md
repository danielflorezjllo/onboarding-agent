# Example: Python Monorepo (Poetry / uv)

This example shows how to customize the onboarding blueprint for a Python monorepo
using Poetry, uv, or similar dependency managers.

---

## Stack Profile

| Aspect          | Technology                            |
| --------------- | ------------------------------------- |
| Language        | Python 3.11+                          |
| Package Manager | Poetry / uv / pip                     |
| Build System    | Pants / Bazel / NX (python plugin)    |
| Framework       | FastAPI / Django / Flask              |
| Infrastructure  | Terraform / Pulumi / AWS CDK (Python) |
| Testing         | pytest / tox / nox                    |
| CI/CD           | GitHub Actions / GitLab CI / Jenkins  |

---

## Phase Customizations

### Phase 1: Prerequisites

**Version Managers:**

| Tool   | Manager | Install Command                                    |
| ------ | ------- | -------------------------------------------------- |
| Python | pyenv   | `pyenv install 3.11.9`                             |
| Poetry | pipx    | `pipx install poetry`                              |
| uv     | curl    | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |

**Detection Commands:**

```bash
# Python version
python3 --version                 # Expected: Python 3.11.x

# Poetry
poetry --version                  # Expected: Poetry 1.8+

# uv (if using)
uv --version                      # Expected: uv 0.4+

# pyenv
pyenv --version
pyenv versions                    # Show installed Python versions
```

### Phase 2: Environment Setup

```bash
# Clone and setup
git clone git@github.com:org/repo.git
cd repo
pyenv install $(cat .python-version)
pyenv local $(cat .python-version)

# Poetry workflow
poetry install                    # Install all dependencies
poetry shell                      # Activate virtual environment

# uv workflow
uv sync                           # Install from pyproject.toml
source .venv/bin/activate
```

**Known Issues:**

- System Python must NOT be used — always use pyenv-managed versions
- Virtual environments must not be committed (add `.venv/` to `.gitignore`)
- Poetry lock file conflicts are common in monorepos — use `poetry lock --no-update`

### Phase 3: Configuration

**Credential Files:**

| File              | Purpose                     | Content Pattern                      |
| ----------------- | --------------------------- | ------------------------------------ |
| `.env`            | Local environment variables | `DATABASE_URL=postgresql://...`      |
| `pyproject.toml`  | Poetry config (no secrets!) | `[tool.poetry.source]`               |
| `~/.pip/pip.conf` | Private PyPI index auth     | `index-url = https://TOKEN@pypi.org` |

### Phase 4: Verification

```bash
# Run all tests
pytest                            # or poetry run pytest
pytest --cov=src --cov-report=term-missing

# Type checking
mypy src/                         # or pyright

# Linting
ruff check .                      # or flake8
ruff format --check .             # or black --check

# Build a specific service
poetry build                      # Build distributions

# Run a service
uvicorn app.main:app --reload     # FastAPI
python manage.py runserver        # Django
flask run                         # Flask
```

### Phase 5: Orientation

**Key Directories:**

```
repo/
├── services/
│   ├── api/              # Main API service (FastAPI/Django)
│   ├── worker/           # Background job workers (Celery/RQ)
│   └── scheduler/        # Cron-like scheduled tasks
├── libs/
│   ├── domain/           # Business logic, models
│   ├── infra/            # Infrastructure abstractions
│   └── shared/           # Cross-cutting utilities
├── infrastructure/
│   ├── terraform/        # Terraform modules
│   └── docker/           # Docker configurations
├── tests/
│   ├── unit/             # Unit tests
│   ├── integration/      # Integration tests
│   └── e2e/              # End-to-end tests
├── pyproject.toml        # Root project configuration
├── .python-version       # pyenv version specification
└── Makefile              # Common commands
```

**Key Commands:**

```bash
# Using Makefile (common in Python repos)
make install              # Setup dependencies
make test                 # Run tests
make lint                 # Run linting
make format               # Format code
make serve                # Start local server
make migrate              # Run DB migrations
```

### Phase 12: First Feature

**Typical Python Service Feature Workflow:**

1. Create Jira ticket
2. Create branch: `feature/JIRA-123-add-endpoint`
3. Write the failing test first (TDD): `tests/unit/test_new_endpoint.py`
4. Implement the endpoint: `services/api/routes/new_endpoint.py`
5. Add Pydantic model: `libs/domain/models/new_model.py`
6. Add DB migration: `alembic revision --autogenerate -m "add new table"`
7. Run tests: `pytest tests/ -v`
8. Run type check: `mypy src/`
9. Format: `ruff format .`
10. Create PR

---

## MCP Servers

```json
{
  "inputs": [
    {
      "id": "GITHUB_PAT",
      "description": "GitHub PAT",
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
| Phases 1-4   | ~45 minutes    |
| Phase 5      | ~20 minutes    |
| Phase 6      | ~20 minutes    |
| Phases 7-9   | ~30 minutes    |
| Phase 10     | ~30 minutes    |
| Phases 11-12 | ~2-3 hours     |
| **Total**    | **~4-6 hours** |
