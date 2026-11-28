# Fleet — installed AI Employees

Generated 2026-11-28 from the kits now in `fleet/<employee>/`.

## Source
- **7 of 8** employee kits pulled from the public repo **`github.com/markfulton/ai-employees`** (`employees/` directory), default branch `main`.
- **Chief of Staff** was supplied by you directly (uploaded kit), kept as your version.

> The earlier `Enochian007/*` repos you pointed me at (`agents`, `HERMES-OMEGA`, `ai-agent-fleet`, `ai-agent-fleet-2026`) were all **empty shells**; the real source is the public `markfulton/ai-employees` repo referenced inside each kit's `employee.json`.

## What "installed" means here
Each employee is a full kit on disk (AGENTS.md, CONTRACT.md, ROLE.md, CAPABILITIES.md, SCHEDULE.md, employee.json, WORK-CYCLE.md, work-profile.json, README.md, plus `routines/`, `scripts/`, `recipes/`, `examples/`, `run/`). To **act as** any employee in this chat, tell me e.g. "run `<routine-id>`" or "act as `<employee>`" and I will follow that employee's CONTRACT/ROLE/SCHEDULE.

Note: the kits are built to run on a local machine with **Node.js >= 18**, a browser, and an OS scheduler (cron/schtasks). This chat environment has none of those, so the routines are installed as **reference + instructions**, not auto-executing jobs. The `scripts/*.mjs` (guard, runlog, copy-check) and `routines/<id>/SKILL.md` are present if you later run them elsewhere.

## Employees (8) · Routines (61)

| # | Employee | Slug | Version | Routines |
|---|----------|------|---------|---------:|
| 1 | Ad Manager Employee | `ad-manager-employee` | 1.9.0 | 7 |
| 2 | Chief of Staff | `chief-of-staff` | 1.9.0 | 7 |
| 3 | Customer Satisfaction Employee | `customer-satisfaction-employee` | 1.10.0 | 9 |
| 4 | GTM Engineer | `gtm-engineer` | 1.10.0 | 8 |
| 5 | Sales Employee | `sales-employee` | 1.11.0 | 7 |
| 6 | SEO/AEO Employee | `seo-employee` | 1.11.0 | 8 |
| 7 | Social Media Employee | `social-media-employee` | 1.10.0 | 7 |
| 8 | Web Dev Employee | `web-dev-employee` | 1.9.0 | 8 |

---

## Ad Manager Employee  (`ad-manager-employee`)

- **Slug:** `ad-manager-employee`  ·  **Version:** 1.9.0  ·  **Role:** Paid acquisition
- **Routines:** 7  ·  **Source:** `fleet/ad-manager-employee/`

| Routine | Days | Fire | Window | Period key | Budget | Browser |
|---|---|---|---|---|---|---|
| `ads-account-intake` | first-weekday | 13:00 | 12:45-17:00 | YYYY-MM | 45 min | conditional |
| `ads-account-read` | mon-fri | 06:45 | 06:30-09:45 | YYYY-MM-DD | 30 min | heavy |
| `ads-build-desk` | mon-fri | 09:15 | 09:00-13:00 | YYYY-MM-DD | 30 min | conditional |
| `ads-change-list` | fri | 16:00 | 15:45-19:00 | YYYY-Www | 35 min | light |
| `ads-creative-retro` | last-weekday | 14:00 | 13:45-17:30 | YYYY-MM | 35 min | light |
| `ads-creative-studio` | mon-fri | 08:15 | 08:00-12:00 | YYYY-MM-DD | 30 min | conditional |
| `ads-desk-standup` | mon-fri | 07:30 | 07:15-11:30 | YYYY-MM-DD | 12 min | never |

Read order for this employee: `AGENTS.md` → `CONTRACT.md` → `ROLE.md` → `CAPABILITIES.md` → `SCHEDULE.md` (routine rows) → `routines/<id>/SKILL.md`.

## Chief of Staff  (`chief-of-staff-employee`)

- **Slug:** `chief-of-staff`  ·  **Version:** 1.9.0  ·  **Role:** Oversight and strategy
- **Routines:** 7  ·  **Source:** `fleet/chief-of-staff-employee/`

| Routine | Days | Fire | Window | Period key | Budget | Browser |
|---|---|---|---|---|---|---|
| `cos-charter-and-fleet-audit` | first-weekday | 12:00 | 11:45-17:00 | YYYY-MM | 45 min | light |
| `cos-decision-brief` | fri | 16:00 | 15:45-19:00 | YYYY-Www | 30 min | never |
| `cos-decision-review` | last-weekday | 13:00 | 12:45-17:30 | YYYY-MM | 30 min | never |
| `cos-fault-dossier` | mon-fri | 14:30 | 14:15-18:00 | YYYY-MM-DD | 25 min | never |
| `cos-fleet-reconcile` | mon-fri | 07:15 | 07:00-11:30 | YYYY-MM-DD | 20 min | never |
| `cos-market-sweep` | wed | 10:00 | 09:45-14:00 | YYYY-Www | 40 min | heavy |
| `cos-metrics-review` | thu | 10:30 | 10:15-15:00 | YYYY-Www | 30 min | conditional |

Read order for this employee: `AGENTS.md` → `CONTRACT.md` → `ROLE.md` → `CAPABILITIES.md` → `SCHEDULE.md` (routine rows) → `routines/<id>/SKILL.md`.

## Customer Satisfaction Employee  (`customer-service-employee`)

- **Slug:** `customer-satisfaction-employee`  ·  **Version:** 1.10.0  ·  **Role:** Support and retention
- **Routines:** 9  ·  **Source:** `fleet/customer-service-employee/`

| Routine | Days | Fire | Window | Period key | Budget | Browser |
|---|---|---|---|---|---|---|
| `csat-churn-watch` | mon-fri | 09:20 | 09:05-13:00 | YYYY-MM-DD | 25 min | conditional |
| `csat-deflection-desk` | wed | 11:00 | 10:45-15:00 | YYYY-Www | 25 min | light |
| `csat-desk-intake` | first-weekday | 13:00 | 12:45-17:00 | YYYY-MM | 45 min | light |
| `csat-desk-standup` | mon-fri | 07:30 | 07:15-11:30 | YYYY-MM-DD | 15 min | never |
| `csat-inbox-sweep` | mon-fri | 06:45 | 06:30-09:45 | YYYY-MM-DD | 25 min | heavy |
| `csat-reply-desk` | mon-fri | 08:15 | 08:00-12:00 | YYYY-MM-DD | 30 min | conditional |
| `csat-review-requests` | mon-fri | 12:00 | 11:45-15:30 | YYYY-MM-DD | 20 min | conditional |
| `csat-satisfaction-report` | fri | 16:00 | 15:45-19:00 | YYYY-Www | 35 min | conditional |
| `csat-taxonomy-refresh` | last-weekday | 14:00 | 13:45-17:30 | YYYY-MM | 35 min | light |

Read order for this employee: `AGENTS.md` → `CONTRACT.md` → `ROLE.md` → `CAPABILITIES.md` → `SCHEDULE.md` (routine rows) → `routines/<id>/SKILL.md`.

## GTM Engineer  (`gtm-engineer-employee`)

- **Slug:** `gtm-engineer`  ·  **Version:** 1.10.0  ·  **Role:** Go to market and launch
- **Routines:** 8  ·  **Source:** `fleet/gtm-engineer-employee/`

| Routine | Days | Fire | Window | Period key | Budget | Browser |
|---|---|---|---|---|---|---|
| `gtm-board-standup` | mon-fri | 07:30 | 07:15-11:30 | YYYY-MM-DD | 12 min | never |
| `gtm-icp-refresh` | last-weekday | 14:00 | 13:45-17:30 | YYYY-MM | 35 min | light |
| `gtm-intake-and-dashboard` | first-weekday | 13:00 | 12:45-17:00 | YYYY-MM | 45 min | light |
| `gtm-launch-step-runner` | mon-fri | 09:15 | 09:00-13:00 | YYYY-MM-DD | 35 min | conditional |
| `gtm-outreach-queue` | mon-fri | 08:15 | 08:00-12:00 | YYYY-MM-DD | 30 min | conditional |
| `gtm-paid-and-tracking-guard` | mon | 11:00 | 10:45-15:00 | YYYY-Www | 20 min | read only |
| `gtm-scoreboard` | fri | 16:00 | 15:45-19:00 | YYYY-Www | 35 min | read only |
| `gtm-signal-sweep` | mon-fri | 06:45 | 06:30-09:45 | YYYY-MM-DD | 25 min | heavy |

Read order for this employee: `AGENTS.md` → `CONTRACT.md` → `ROLE.md` → `CAPABILITIES.md` → `SCHEDULE.md` (routine rows) → `routines/<id>/SKILL.md`.

## Sales Employee  (`sales-employee`)

- **Slug:** `sales-employee`  ·  **Version:** 1.11.0  ·  **Role:** Pipeline and outreach
- **Routines:** 7  ·  **Source:** `fleet/sales-employee/`

| Routine | Days | Fire | Window | Period key | Budget | Browser |
|---|---|---|---|---|---|---|
| `sales-desk-setup` | first-weekday | 11:00 | 10:45-15:00 | YYYY-MM | 45 min | light |
| `sales-desk-standup` | mon-fri | 07:30 | 07:15-11:30 | YYYY-MM-DD | 12 min | never |
| `sales-first-touch-drafts` | mon-fri | 08:15 | 08:00-12:00 | YYYY-MM-DD | 30 min | heavy |
| `sales-followup-sweep` | mon-fri | 13:30 | 13:15-17:00 | YYYY-MM-DD | 35 min | heavy |
| `sales-pipeline-review` | fri | 16:00 | 15:45-19:00 | YYYY-Www | 35 min | conditional |
| `sales-prospect-sweep` | mon-fri | 06:45 | 06:30-09:45 | YYYY-MM-DD | 25 min | heavy |
| `sales-qualification-refresh` | last-weekday | 11:30 | 11:15-15:30 | YYYY-MM | 30 min | light |

Read order for this employee: `AGENTS.md` → `CONTRACT.md` → `ROLE.md` → `CAPABILITIES.md` → `SCHEDULE.md` (routine rows) → `routines/<id>/SKILL.md`.

## SEO/AEO Employee  (`seo-employee`)

- **Slug:** `seo-employee`  ·  **Version:** 1.11.0  ·  **Role:** Search, content and answer visibility
- **Routines:** 8  ·  **Source:** `fleet/seo-employee/`

| Routine | Days | Fire | Window | Period key | Budget | Browser |
|---|---|---|---|---|---|---|
| `seo-calendar-refill` | wed | 13:00 | 12:45-17:00 | YYYY-Www | 40 min | conditional |
| `seo-draft-run` | mon-fri | 08:00 | 07:45-12:00 | YYYY-MM-DD | 40 min | conditional |
| `seo-index-sweep` | tue | 11:00 | 10:45-16:00 | YYYY-Www | 40 min | heavy |
| `seo-intake-and-map` | first-weekday | 14:30 | 14:15-18:00 | YYYY-MM | 45 min | conditional |
| `seo-publish-run` | mon-fri | 09:15 | 09:00-13:00 | YYYY-MM-DD | 30 min | conditional |
| `seo-rank-review` | fri | 16:00 | 15:45-19:00 | YYYY-Www | 40 min | heavy |
| `seo-standup` | mon-fri | 07:15 | 07:00-11:30 | YYYY-MM-DD | 12 min | never |
| `seo-answer-visibility` | thu | 11:00 | 10:45-14:00 | YYYY-Www | 40 min | conditional |

Read order for this employee: `AGENTS.md` → `CONTRACT.md` → `ROLE.md` → `CAPABILITIES.md` → `SCHEDULE.md` (routine rows) → `routines/<id>/SKILL.md`.

## Social Media Employee  (`social-media-employee`)

- **Slug:** `social-media-employee`  ·  **Version:** 1.10.0  ·  **Role:** Audience and distribution
- **Routines:** 7  ·  **Source:** `fleet/social-media-employee/`

| Routine | Days | Fire | Window | Period key | Budget | Browser |
|---|---|---|---|---|---|---|
| `soc-calendar-standup` | mon-fri | 06:50 | 06:40-07:20 | YYYY-MM-DD | 12 min | never |
| `soc-draft-queue` | mon-fri | 09:15 | 09:05-15:00 | YYYY-MM-DD | 35 min | conditional |
| `soc-engagement-sweep` | mon-fri | 05:45 | 05:30-08:00 | YYYY-MM-DD | 40 min | heavy |
| `soc-intake-and-voice` | first-weekday | 13:00 | 12:45-17:00 | YYYY-MM | 45 min | light |
| `soc-material-sweep` | mon-fri | 08:10 | 08:00-12:30 | YYYY-MM-DD | 35 min | heavy |
| `soc-performance-review` | fri | 16:00 | 15:45-19:00 | YYYY-Www | 40 min | heavy |
| `soc-publish-run` | mon-fri | 07:25 | 07:22-11:00 | YYYY-MM-DD | 20 min | light |

Read order for this employee: `AGENTS.md` → `CONTRACT.md` → `ROLE.md` → `CAPABILITIES.md` → `SCHEDULE.md` (routine rows) → `routines/<id>/SKILL.md`.

## Web Dev Employee  (`web-dev-employee`)

- **Slug:** `web-dev-employee`  ·  **Version:** 1.9.0  ·  **Role:** Engineering and maintenance
- **Routines:** 8  ·  **Source:** `fleet/web-dev-employee/`

| Routine | Days | Fire | Window | Period key | Budget | Browser |
|---|---|---|---|---|---|---|
| `web-dependency-run` | wed | 13:30 | 13:15-17:00 | YYYY-Www | 40 min | conditional |
| `web-fix-runner` | mon-fri | 08:10 | 08:00-13:00 | YYYY-MM-DD | 40 min | conditional |
| `web-guardrail-review` | last-weekday | 16:45 | 16:30-19:30 | YYYY-MM | 20 min | never |
| `web-inventory-refresh` | first-weekday | 11:45 | 11:30-16:00 | YYYY-MM | 45 min | light |
| `web-platform-guard` | mon | 10:30 | 10:15-15:00 | YYYY-Www | 30 min | heavy |
| `web-site-sweep` | mon-fri | 06:45 | 06:30-09:45 | YYYY-MM-DD | 25 min | heavy |
| `web-standup` | mon-fri | 07:30 | 07:15-11:30 | YYYY-MM-DD | 15 min | never |
| `web-weekly-report` | fri | 15:30 | 15:15-18:00 | YYYY-Www | 35 min | light |

Read order for this employee: `AGENTS.md` → `CONTRACT.md` → `ROLE.md` → `CAPABILITIES.md` → `SCHEDULE.md` (routine rows) → `routines/<id>/SKILL.md`.
