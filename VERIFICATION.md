# Verification log

**As of: 2026-12-17.** Star counts change daily; re-check before quoting them in a CV or interview. "Source" says how each fact was checked. "Re-checked 12-17" means I queried it again via the GitHub API or the upstream file while writing this repo.

## Upstream repositories

| Repo | Stars | Licence (summary) | Source | Notes |
| --- | --- | --- | --- | --- |
| [medusajs/medusa](https://github.com/medusajs/medusa) | **37,736** | MIT, except enterprise paths (RBAC, auth-OIDC, audit) under a separate enterprise licence | Re-checked 12-17: root has `LICENSE` plus `ENTERPRISE-LICENSE.md`; GitHub SPDX shows `NOASSERTION` because of the dual files | Live count on 12-17 was 37,737 (+1) |
| [formbricks/formbricks](https://github.com/formbricks/formbricks) | **13,401** | AGPLv3 core; MIT for `packages/js`, `android`, `ios`, `api`, `surveys`, `survey-ui`; `apps/web/modules/ee` under its own licence | Re-checked 12-17: root `LICENSE` header lists exactly these paths | |
| [dittofeed/dittofeed](https://github.com/dittofeed/dittofeed) | **3,117** | MIT | Re-checked 12-17 (SPDX `MIT`) | **Last push 2026-10-12**: about 2 months without a push to the default branch; factor into how much to rely on upstream changes |
| [twentyhq/twenty](https://github.com/twentyhq/twenty) | **62,322** | AGPLv3 core; MIT for the app toolkit (CLI, `twenty-sdk`, `twenty-client-sdk`, `create-twenty-app`, `twenty-shared`), `twenty-ui`, and `packages/twenty-apps`; files marked `/* @license Enterprise */` are commercial | Re-checked 12-17: root `LICENSE` text | The licence also grants a **"Twenty Application Exception"** (AGPLv3 section 7 additional permission) for apps; read it before publishing project 4 |
| [novuhq/novu](https://github.com/novuhq/novu) | **40,520** | MIT outside the enterprise paths (`LICENSE-MIT`, `LICENSE-ENTERPRISE`, `EE-PACKAGES-LICENSE`; `enterprise/` is a private submodule) | Re-checked 12-17: root file list, SPDX `NOASSERTION` | Default branch `next` |
| [CacheControl/json-rules-engine](https://github.com/CacheControl/json-rules-engine) | **3,155** | ISC | Re-checked 12-17 | Last push 2026-02-16 |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | **28,514** | MIT | Re-checked 12-17 | |

## Gaps that justify the projects

| Gap | Status on 2026-12-17 | Source |
| --- | --- | --- |
| Medusa official loyalty plugin | **Exists**: `@medusajs/loyalty-plugin` (MIT) in `packages/plugins/loyalty`, described as "Loyalty – Gift Cards". It covers **gift cards and store credit only**, with no points or tiers | Re-checked 12-17: `package.json` on `develop` |
| Medusa loyalty-points tutorial | **Exists** (official docs recipe for a simple points system). Project 1 positions itself as the production-grade version (ledger, idempotency, refunds, expiry), not as a first loyalty implementation | From the project brief; I did not open the tutorial page today |
| Dittofeed MCP server | **None found** | GitHub code search for `modelcontextprotocol` in `dittofeed/dittofeed` returned no results on 12-17. Code search only covers the indexed default branch; a docs search is still worth doing |
| Novu MSG91 SMS provider | **Missing.** `packages/providers/src/lib/sms/` on `next` has no `msg91` (it does have `gupshup`) | Re-checked 12-17: directory listing |
| Novu Indian WhatsApp BSP | **Missing.** `packages/providers/src/lib/chat/` has `whatsapp-business` (Meta Cloud API) but no `interakt` / `aisensy`; no issues or PRs mention either | Re-checked 12-17: directory listing plus issue/PR search |
| Novu issue [#4177](https://github.com/novuhq/novu/issues/4177) | **Open** since 2023-09, label `triage`, still assigned to `shivam-jainn`; last comment 2024-07-09 (another user asking the assignee for an update) | Re-checked 12-17 |
| Novu PR [#7693](https://github.com/novuhq/novu/pull/7693) "feat(providers): Add Msg91 Sms" by `usr3` | **Closed 2025-07-25 as stale**, never reviewed, no reviewers assigned; +156 lines; used `content` as the template ID and raw axios, and had no error handling | Re-checked 12-17: `gh pr view` / `gh pr diff` |
| Recent merged SMS providers (the pattern to copy) | [#11937](https://github.com/novuhq/novu/pull/11937) Ruach SMS: opened 2026-07-14, merged 2026-07-22, approved by `scopsy` after a greptile bot review and a request for proof screenshots. [#10531](https://github.com/novuhq/novu/pull/10531) CM.com: 2026-03-30 to 03-31. [#9380](https://github.com/novuhq/novu/pull/9380) iSendPro: 2025-10-21 to 11-09 | Re-checked 12-17 |
| Novu docs location | `novuhq/docs` is **archived**; provider docs live in the monorepo at `docs/platform/integrations/sms/*.mdx`, with nav in `docs/docs.json` | Re-checked 12-17 |
| Novu PR title rules | Conventional Commits, **scope required** (workspace package names plus `docs`); the `fixes NV-XXX` Linear suffix is enforced only for team members | `.github/workflows/conventional-commit.yml` on `next` |

## Vendor API facts (Novu phase 1 and 2)

| Fact | Source | Confidence |
| --- | --- | --- |
| MSG91 Flow v5: `POST https://control.msg91.com/api/v5/flow`, `authkey` header, body `{ template_id, recipients: [{ mobiles, ...vars }], short_url?, realTimeResponse? }` | Several third-party integrations and MSG91 marketing/help pages; the official docs page did not render for fetching | Medium. Confirm with a live `curl` |
| MSG91 success body `{ type: "success", message: "<request_id>" }` | #7693's test mock plus common usage | **Low**. Not confirmed from official docs |
| MSG91 legacy text API with `DLT_TE_ID` (`sendhttp.php`, `v2/sendsms`) is still referenced in MSG91 help pages | msg91.com/help integration guides | Medium |
| DLT: PE ID, header and template registration mandatory; header category suffixes (`-P/-S/-T/-G`) since 2025-05 | msg91.com DLT guides | Medium–high |
| Interakt: `POST https://api.interakt.ai/v1/public/message/`, `Authorization: Basic <key>`, `type: "Template"`, `template { name, languageCode, bodyValues, ... }`; returns `{ result, message, id }`; no public API on Starter; 300/600 req/min on Growth/Advanced | interakt.shop resource centre | Medium–high |
| AiSensy: `POST https://backend.aisensy.com/campaign/t1/api/v2`, `apiKey` in body, requires a **Live API campaign per template**, `userName` required, creates contacts; returns `{ success, submitted_message_id }` | wiki.aisensy.com API reference | Medium–high |

## Portfolio repositories (mine)

| Repo | State on 2026-12-17 |
| --- | --- |
| github.com/NEHA-SHANDILYA/novu | **Exists** (fork of `novuhq/novu`) |
| github.com/NEHA-SHANDILYA/medusa-loyalty-ledger | Not yet on GitHub (local design docs exist) |
| github.com/NEHA-SHANDILYA/formbricks-feedback-intelligence | Not yet on GitHub (local design docs exist) |
| github.com/NEHA-SHANDILYA/dittofeed-campaign-agent | Not yet on GitHub (local scaffold exists) |
| github.com/NEHA-SHANDILYA/twenty-guest-360 | Not yet on GitHub; no local folder yet |
