# Tool Access Validation — Template

> **Reference for the Onboarding Agent — Phases 8 & 9.**
> CUSTOMIZE: Replace placeholder URLs and tool names with your organization's actual tools.

---

## Phase 8: HR & Admin Onboarding

### 8.1 Review and Sign All Policies

Navigate to your onboarding packet. Review and electronically sign all company policies within your first week.

### 8.2 Complete All Onboarding Tasks

Your HR platform will have assigned onboarding tasks:

- Personal information verification
- Emergency contact details
- Tax/payroll setup
- Equipment acknowledgment
- Compliance training

Check back daily until complete.

---

## Phase 9: Tool Access Validation

Verify that you can log into each tool below. Most use **SSO** — click the SSO button and use your company credentials.

If any tool denies access, contact your team lead or raise a support ticket.

> **CUSTOMIZE:** Replace each tool with your org's actual tools, URLs, and authentication methods.

### 9.1 Project Management — Jira / Linear / Shortcut

**URL:** `https://YOUR_PROJECT_MANAGEMENT_URL`
**Auth:** SSO

Where all work is tracked — stories, bugs, epics. Your team lead will share your board.

**Verify:** Log in → you should see the dashboard. Ask your team lead for your board name.

### 9.2 Documentation — Confluence / Notion / GitBook

**URL:** `https://YOUR_DOCS_URL`
**Auth:** SSO

Internal documentation — architecture decisions, runbooks, onboarding guides, team spaces.

**Verify:** Log in → browse to your team's space.

### 9.3 Secrets Management — 1Password / Vault / AWS Secrets Manager

**URL:** `https://YOUR_SECRETS_URL`
**Auth:** Company credentials

Shared vaults contain team credentials, API keys, and service accounts.

**Verify:** Log in → you should see your personal vault. Ask your team lead to share relevant team vaults.

### 9.4 Cloud Console — AWS / GCP / Azure

**URL:** `https://YOUR_CLOUD_CONSOLE_URL`
**Auth:** SSO

Where you manage cloud infrastructure. Your team lead will request account access.

**Verify:** Log in → you should see accessible accounts/projects.

### 9.5 Observability — New Relic / Datadog / Grafana

**URL:** `https://YOUR_OBSERVABILITY_URL`
**Auth:** SSO

Application performance, logs, error tracking, dashboards, alerting.

**Verify:** Log in → you should see the dashboard with entities.

### 9.6 Engineering Metrics — Plandek / LinearB / Sleuth

**URL:** `https://YOUR_METRICS_URL`
**Auth:** Company credentials or SSO

Engineering delivery metrics — cycle time, throughput, deployment frequency.

**Verify:** Log in → you should see dashboards.

### 9.7 Product Analytics (Optional) — Pendo / Amplitude / Mixpanel

**URL:** `https://YOUR_ANALYTICS_URL`
**Auth:** Company credentials or SSO

Product analytics — user behavior, feature adoption, in-app guides.

**Verify:** Log in → you should see the dashboard. Access may be role-dependent.

---

## Access Troubleshooting

| Issue                       | Action                                                           |
| --------------------------- | ---------------------------------------------------------------- |
| "Access Denied" on any tool | Ask your team lead to request access via your IT support system  |
| SSO login loop or error     | Clear browser cookies, try incognito, or use a different browser |
| Secrets vault empty         | Ask your team lead to share relevant team vaults                 |
| Cloud account list empty    | Account permissions need provisioning — ask your team lead       |
| Observability "No accounts" | Ask in the engineering/SRE channel for account access            |

**IT Support:** `https://YOUR_IT_SUPPORT_URL`
