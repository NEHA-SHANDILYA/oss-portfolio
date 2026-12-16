# oss-portfolio

The hub for my open-source portfolio: five projects built on top of, or contributed to, well-known open-source products. Together they form one realistic stack for **guest engagement in multi-outlet F&B (food and beverage) and retail**, the same domain I work in day to day on Prism (loyalty, CRM and feedback) at uEngage.

I'm Neha Shandilya, a Node.js / TypeScript developer with about 4 years of experience, building products end to end and integrating WhatsApp, SMS, push and payments.

> **Status (2026-12-17):** all five are in the design or early-build phase. Nothing below is merged or published yet. Facts about upstream projects are dated and sourced in [VERIFICATION.md](VERIFICATION.md).

## The five projects

| # | Project | Upstream | Upstream licence | Lives in | Targets roles |
| --- | --- | --- | --- | --- | --- |
| 0 | **Novu India providers** (MSG91 SMS, then maybe Interakt WhatsApp) | [novuhq/novu](https://github.com/novuhq/novu) | MIT outside the enterprise paths | Fork [NEHA-SHANDILYA/novu](https://github.com/NEHA-SHANDILYA/novu) plus [`novu-india-providers/`](novu-india-providers/) in this repo | Backend / integrations engineer, notification and messaging infra, OSS-first companies |
| 1 | **medusa-loyalty-ledger** | [medusajs/medusa](https://github.com/medusajs/medusa) | MIT, except enterprise paths (RBAC, auth-OIDC, audit) | [NEHA-SHANDILYA/medusa-loyalty-ledger](https://github.com/NEHA-SHANDILYA/medusa-loyalty-ledger) | Backend engineer (commerce, loyalty, fintech-adjacent), data-correctness and distributed-systems roles |
| 2 | **formbricks-feedback-intelligence** | [formbricks/formbricks](https://github.com/formbricks/formbricks) | AGPLv3 core; MIT SDK packages; separate `ee` licence | [NEHA-SHANDILYA/formbricks-feedback-intelligence](https://github.com/NEHA-SHANDILYA/formbricks-feedback-intelligence) | Applied AI / LLM engineer, AI product engineer, backend with evals |
| 3 | **dittofeed-campaign-agent** | [dittofeed/dittofeed](https://github.com/dittofeed/dittofeed) | MIT | [NEHA-SHANDILYA/dittofeed-campaign-agent](https://github.com/NEHA-SHANDILYA/dittofeed-campaign-agent) | AI agent / MCP engineer, martech and CRM platform roles |
| 4 | **twenty-guest-360** | [twentyhq/twenty](https://github.com/twentyhq/twenty) | AGPLv3 core; MIT app toolkit and `packages/twenty-apps` | [NEHA-SHANDILYA/twenty-guest-360](https://github.com/NEHA-SHANDILYA/twenty-guest-360) | Full-stack product engineer, CRM / integrations, solutions engineer |

Each of my own repos is MIT-licensed. None of them copies AGPL code. Projects 2 and 4 talk to Formbricks and Twenty only over their public webhooks and APIs, and project 4 is built with Twenty's MIT-licensed app toolkit. The repos in rows 1–4 will be published under these names; the Novu fork already exists.

### 0. Novu India providers

Novu (about 40k★) is open-source notification infrastructure, but it has no MSG91 provider, even though MSG91 is one of India's most-used SMS gateways and the request ([#4177](https://github.com/novuhq/novu/issues/4177)) has been open since 2023. An earlier PR ([#7693](https://github.com/novuhq/novu/pull/7693)) was closed as stale without a review. I'm adding a `msg91-sms` provider that sends through MSG91's DLT-compliant Flow API v5. The template ID and variables come from Novu's layered provider overrides, and the step fails fast when a template ID is missing. It ships with nock tests, a docs page and an end-to-end proof. A WhatsApp BSP provider (Interakt, not AiSensy) is a possible phase 2, **only if a maintainer wants it**, since Novu already supports Meta's Cloud API directly. Everything lives in [`novu-india-providers/`](novu-india-providers/): [PRD](novu-india-providers/PRD.md), [contribution plan](novu-india-providers/CONTRIBUTION_PLAN.md), [implementation sketch](novu-india-providers/IMPLEMENTATION_SKETCH.md), [interview guide](novu-india-providers/INTERVIEW_GUIDE.md).

### 1. medusa-loyalty-ledger

A points-and-tiers loyalty plugin for Medusa v2, built on a **double-entry points ledger**, so every balance is auditable and every point can be traced to the order that created it. Order earning is idempotent, refunds reverse correctly (including after points are spent), lots expire FIFO without racing redemptions, earn and burn rules are JSON ([json-rules-engine](https://github.com/CacheControl/json-rules-engine)), and every multi-step operation is a Medusa workflow with compensation. It complements, and doesn't duplicate, Medusa's official `@medusajs/loyalty-plugin`, which covers only gift cards and store credit: customers burn points *into* an official store-credit account. Medusa's own loyalty-points tutorial shows the simple version; this repo is about what breaks at real order volume.

### 2. formbricks-feedback-intelligence

Turns raw restaurant feedback into action within a minute. A service receives Formbricks survey webhooks (signature-verified and deduplicated), queues them, redacts PII, and classifies each response with an LLM (sentiment, topics with evidence, urgency, outlet, draft reply). It uses cheap-to-strong model routing, starts deterministic service-recovery flows, and shows per-outlet trends. A [promptfoo](https://github.com/promptfoo/promptfoo) eval suite on a labelled English and Hinglish golden set gates every prompt change, with per-label precision and recall, cost per 1,000 reviews and latency.

### 3. dittofeed-campaign-agent

An **MCP server** that lets an AI agent plan, dry-run and, after explicit human approval, create campaigns in Dittofeed, the open-source customer-engagement platform. Dittofeed has no MCP server today. The agent can read segments, journeys and templates, propose a campaign, estimate its audience and show a dry run, but it can't send anything without a human approving it. It comes with evals for plan quality and safety (no unapproved sends, no audience blow-ups).

### 4. twenty-guest-360

A Twenty CRM app that gives front-of-house and CX teams **one guest record**: loyalty balance, tier and ledger history (from project 1), feedback, sentiment and open recovery cases (from project 2), and recent campaign touches (from project 3), next to the CRM's own contact timeline. It's built with Twenty's MIT app toolkit, so it can be installed into any Twenty workspace without forking the AGPL core.

## How they connect

```mermaid
flowchart LR
  subgraph Commerce
    M[1 · medusa-loyalty-ledger<br/>points, tiers, ledger]
  end
  subgraph Feedback
    F[2 · formbricks-feedback-intelligence<br/>LLM triage, recovery]
  end
  subgraph Engagement
    D[3 · dittofeed-campaign-agent<br/>MCP, human-approved campaigns]
  end
  N[0 · Novu<br/>incl. MSG91 SMS provider]
  T[4 · twenty-guest-360<br/>one guest record]

  M -- tier upgrade, points expiring --> N
  F -- manager alert, apology + coupon --> N
  D -- approval requests, run summaries --> N
  M -- balance, tier, ledger --> T
  F -- feedback, sentiment, cases --> T
  D -. campaign touches .-> T
  N -- SMS / WhatsApp / push / in-app --> G((Guest & staff))
```

- **Novu is the notification layer for projects 1–3.** Loyalty events (tier upgrade, points about to expire), service recovery (manager alert, apology with coupon after approval), and the campaign agent's approval requests and run summaries all go through Novu workflows. For Indian guests and staff, SMS goes out via the MSG91 provider from project 0.
- **Twenty consumes projects 1 and 2** (and optionally 3) to build the guest 360 view.
- **Projects 1 and 2 share an identity key** (guest phone in E.164, plus the brand's customer ID), so the guest record in project 4 joins cleanly.

## Suggested build order

Assumes about 10–12 focused hours a week alongside a full-time job. Estimates are rough.

| Order | Project | Build effort | Calendar weeks | Why here |
| --- | --- | --- | --- | --- |
| 1st | **0 · Novu MSG91** | about 1 week | Weeks 1–2, then review runs in the background | Smallest scope; the upstream review is the slow part (recent provider PRs took 1–19 days to merge once complete), so start the clock first |
| 2nd | **1 · medusa-loyalty-ledger** | 4 weeks | Weeks 2–5 | Core domain project with the most depth (ledger invariants, idempotency, sagas); projects 2 and 4 reuse its identity model |
| 3rd | **2 · formbricks-feedback-intelligence** | 3 weeks | Weeks 6–8 | Adds the applied-AI and evals story; plugs into Novu for recovery flows |
| 4th | **3 · dittofeed-campaign-agent** | 2 weeks | Weeks 9–10 | Smaller surface (MCP tools over Dittofeed's API); benefits from the eval habits built in project 2 |
| 5th | **4 · twenty-guest-360** | 2–3 weeks | Weeks 11–13 | Integration capstone: only meaningful once 1 and 2 produce real data |

In total that's about 13 calendar weeks. If time is short, ship 0 → 1 → 2 and treat 3 and 4 as stretch goals.

## Repo layout

```
oss-portfolio/
├── README.md               ← this file
├── VERIFICATION.md         ← dated, sourced facts (stars, licences, gaps)
├── LICENSE                 ← MIT
└── novu-india-providers/
    ├── PRD.md
    ├── CONTRIBUTION_PLAN.md
    ├── IMPLEMENTATION_SKETCH.md
    └── INTERVIEW_GUIDE.md
```

## Licence

The docs in this repo are MIT, © 2026 Neha Shandilya (see [LICENSE](LICENSE)). Upstream project names and logos belong to their owners.
