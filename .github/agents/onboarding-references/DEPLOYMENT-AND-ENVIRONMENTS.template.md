# Deployment, Environments & Regions — Template

> **Reference for the Onboarding Agent — Phase 5.6.**
> CUSTOMIZE: Replace with your organization's deployment model, environments, and infrastructure.

---

## How Deployment Works

> **CUSTOMIZE:** Describe your deployment model (GitOps, CI/CD push, manual, etc.)

```
High-level deployment flow:

┌─────────────┐     ┌──────────────────────┐     ┌─────────────────┐
│  CI/CD      │────▶│  Deployment Target   │────▶│  Orchestrator   │
│  Pipeline   │     │  (Git repo / API)    │     │  (Flux/Argo/K8s)│
│  (builds &  │     │                      │     │                 │
│   packages) │     │  Manifests/configs   │     │  Applies changes│
└─────────────┘     └──────────────────────┘     └─────────────────┘
```

---

## Environments

> **CUSTOMIZE:** List your environment tiers.

| Environment     | Purpose                                      |
| --------------- | -------------------------------------------- |
| **Development** | Internal dev/test — where engineers test PRs |
| **Staging**     | Pre-production QA                            |
| **Production**  | Live customer-facing environment             |

---

## Regions (if multi-region)

> **CUSTOMIZE:** List your regions per environment. Remove this section if single-region.

### Development

| Region ID | Location | Cloud Region |
| --------- | -------- | ------------ |
| **dev1**  | US East  | us-east-1    |

### Staging

| Region ID  | Location | Cloud Region |
| ---------- | -------- | ------------ |
| **stg-us** | US       | us-east-1    |
| **stg-eu** | Europe   | eu-west-1    |

### Production

| Region ID  | Location | Cloud Region   |
| ---------- | -------- | -------------- |
| **prd-us** | US       | us-east-1      |
| **prd-eu** | Europe   | eu-west-1      |
| **prd-ap** | Asia-Pac | ap-southeast-2 |

---

## Deployment Repositories / Targets

> **CUSTOMIZE:** Describe where deployments are managed.

| Environment | Target                      | Regions                |
| ----------- | --------------------------- | ---------------------- |
| Development | [dev deployment target]     | dev1                   |
| Staging     | [staging deployment target] | stg-us, stg-eu         |
| Production  | [prod deployment target]    | prd-us, prd-eu, prd-ap |

---

## Testing URLs

> **CUSTOMIZE:** List URLs for each environment that developers can access.

| Environment | Region | URL                           |
| ----------- | ------ | ----------------------------- |
| Development | US     | `https://dev.YOUR_DOMAIN.com` |
| Staging     | US     | `https://stg.YOUR_DOMAIN.com` |
| Production  | US     | `https://YOUR_DOMAIN.com`     |

---

## The Developer's Code Journey

```
PR → Development (auto-deploy) → Merge → Staging → Production

Each stage adds confidence:
  Development: Does it work?
  Staging: Does it work at scale? With real-ish data?
  Production: Ship it!
```

---

## Summary Diagram

> **CUSTOMIZE:** Replace with your actual architecture.

```
                        ┌─────────────────────────┐
                        │    Your Repository       │
                        │    (monorepo/polyrepo)   │
                        └───────────┬──────────────┘
                                    │
                              CI/CD Pipeline
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
            ┌──────────┐   ┌──────────────┐   ┌──────────────┐
            │   Dev    │   │   Staging    │   │  Production  │
            │          │   │              │   │              │
            │  dev1    │   │  stg-us      │   │  prd-us      │
            │          │   │  stg-eu      │   │  prd-eu      │
            │          │   │              │   │  prd-ap      │
            └──────────┘   └──────────────┘   └──────────────┘
```
