# PRD: India providers for Novu (MSG91 SMS, then a WhatsApp BSP)

| | |
| --- | --- |
| Upstream | [novuhq/novu](https://github.com/novuhq/novu), default branch `next`, MIT outside `enterprise/` and `packages/` enterprise paths |
| Tracking issue | [novuhq/novu#4177](https://github.com/novuhq/novu/issues/4177), "Add MSG91 Integration provider for SMS" (open since 2023-09, label `triage`) |
| Prior attempt | [novuhq/novu#7693](https://github.com/novuhq/novu/pull/7693), closed as stale on 2025-07-25, never reviewed |
| Fork | [github.com/NEHA-SHANDILYA/novu](https://github.com/NEHA-SHANDILYA/novu) |
| Author | Neha Shandilya |
| Status | Draft, 2026-12-17 |

Items marked **[VERIFY]** are assumptions I have not yet confirmed against a live MSG91 account or the current Novu code. Each one has to be resolved before the PR leaves draft.

---

## 1. Problem

Novu has around 40 SMS providers, but none of them is MSG91, one of the most widely used SMS gateways in India. The only India-focused SMS provider in Novu today is `gupshup`. Its docs show DLT fields passed through provider overrides, but I have not checked whether the snake_case transform delivers them correctly (see the open questions in section 12).

Indian teams that already send OTPs and transactional SMS through MSG91 currently have three options in Novu:

1. Use the generic `sms-webhook` provider and host their own relay to MSG91. That means another service to run and monitor.
2. Switch gateways. That is unrealistic: their DLT registrations (sender IDs, templates, PE-TM chains) are already mapped inside MSG91.
3. Leave Novu out of the SMS path.

Issue #4177 has asked for this since September 2023. One attempt, #7693, was opened and then auto-closed as stale without a review. The demand is real and the provider is still missing.

## 2. Why India needs this to be template-first (DLT)

India's SMS rules are unlike any other market Novu supports. A provider that simply forwards free text will fail in production.

- **TRAI TCCCPR / DLT.** Since 2020 every commercial SMS to an Indian number must be backed by a business registered as a **Principal Entity (PE)**, a registered **header** (the sender ID, usually 6 characters), and a **content template** approved on an operator's DLT portal (Jio, Airtel, Vi, BSNL and others). Every message must carry the PE ID and the template ID.
- **Templates are exact-match.** The text sent must match the approved template exactly, apart from `{#var#}` placeholders. If a single character differs, the DLT scrubber rejects the message.
- **Header suffixes.** Since May 2025 operators add a category suffix to the header (`-P` promotional, `-S` service, `-T` transactional, `-G` government). The suffix is applied at delivery; the API caller does not send it. **[VERIFY]** that MSG91 handles this transparently.
- **How MSG91 models it.** The customer maps the PE ID to a sender ID once in the MSG91 dashboard. They then create an MSG91 **Flow / SMS template** linked to the DLT template ID, using `##var##` placeholders. At send time the API takes the **MSG91 template ID** plus variable values, and MSG91 attaches the DLT IDs itself.
- **Most DLT failures are asynchronous.** MSG91 publishes a long list of DLT failure reasons, such as "Template not matched on DLT", "Header (Sender ID) not registered for Template on DLT" and "DLT Entity ID not matched with Header". These show up in **delivery reports**, not in the send API response. An HTTP 200 from MSG91 means "accepted", not "delivered".

**Product consequence:** the core input to an MSG91 send is the template ID plus variables, not message text. Novu's SMS step is built around a rendered `content` string. The provider has to bridge that gap clearly and without silent behaviour.

## 3. Goals

1. Add `msg91-sms` as a first-class Novu SMS provider. It appears in the integration store with a logo, credentials form and docs page.
2. Send through MSG91's **Flow API v5** (`POST https://control.msg91.com/api/v5/flow`, `authkey` header). This is the DLT-compliant path MSG91 promotes for India.
3. Let workflow authors pass the **template ID and variables** through Novu's existing override mechanisms, with no new core concepts:
   - `overrides.providers['msg91-sms']`, which supports trigger, workflow and step layers through `combineProviderOverrides`
   - `overrides.sms.customData`, following the precedent set by the Gupshup `dltTemplateId`
4. Fail loudly and readably on misconfiguration (missing template ID, bad auth key, MSG91 `type: "error"` responses), so the Novu activity feed shows an actionable error.
5. Ship tests in the style the repo already uses: vitest plus `nock`, or vitest plus `vi.mock('axios')`.
6. Ship a docs page in the same PR (`docs/platform/integrations/sms/msg91.mdx`, plus a `docs/docs.json` nav entry).

## 4. Non-goals (v1)

- **Delivery-report webhooks** (`getMessageId` / `parseEventBody`). These are worth a follow-up PR once v1 is merged.
- **Free-text sending** through MSG91's legacy `sendhttp.php` / `v2/sendsms` with `DLT_TE_ID`. This is deferred and listed as an open question for maintainers (section 12). It would let Novu's content editor work as-is, but it depends on legacy endpoints whose long-term support I can't confirm.
- **MSG91 OTP API** (`/api/v5/otp`). That is a verification product, not a notification channel.
- **Bulk fan-out** of many recipients per request. Novu sends one message per subscriber per step, so one recipient per call is correct.
- **Retries inside the provider.** `createProviderHttpClient` deliberately does not retry because sends are not idempotent. Retries stay with the Novu worker.
- **WhatsApp, Voice, RCS or Email via MSG91.** These are separate providers, if anyone wants them.
- **A custom API base URL credential.** #7693 added `ApiURL`. MSG91 has a single public host, and tests use `nock`, so it isn't needed.

## 5. Users and stories

- **Indian SaaS / D2C / F&B backend developer.** "I already have DLT templates mapped in MSG91. I want Novu to orchestrate SMS alongside push, email and in-app without rebuilding my DLT setup."
- **Workflow author in the Novu dashboard.** "I set the MSG91 template ID once on the SMS step and map payload fields to the template variables."
- **Ops / on-call.** "When MSG91 rejects a send, Novu's activity feed tells me why (bad key, unknown template), and I know DLT rejections show up in MSG91's delivery report."

## 6. Functional requirements

### 6.1 Request mapping

| Novu input | MSG91 Flow v5 field | Notes |
| --- | --- | --- |
| `credentials.apiKey` | header `authkey` | Required |
| `options.to` | `recipients[0].mobiles` | Normalised: strip `+`, spaces, dashes and brackets. Country code required (`91XXXXXXXXXX`). Do not guess a country. **[VERIFY]** whether MSG91 rejects or defaults 10-digit numbers |
| `templateId` from provider overrides, falling back to `customData.templateId` | `template_id` | Required. Missing gives a clear error (6.3) |
| `variables` (object) from provider overrides, falling back to `customData.variables` | spread into `recipients[0]` (for example `{ "var1": "Asha", "otp": "4821" }`) | Keys must match the `##var##` names in the MSG91 template |
| `options.from`, falling back to `credentials.from` | `sender` | Optional. Only used when the Flow's sender is set to "FromAPI". **[VERIFY]** precedence |
| `shortUrl`, `shortUrlExpiry`, `realTimeResponse` from provider overrides | `short_url`, `short_url_expiry`, `realTimeResponse` | Optional; sent only when set. **[VERIFY]** value types (`"0"`/`"1"` strings) |
| any other `bridgeProviderData` / `_passthrough` | merged by `BaseProvider.transform` | Standard Novu escape hatch |
| `options.content` | not sent | Documented clearly. See section 12 for the content-mode question |

### 6.2 Response mapping

| MSG91 response | Novu result |
| --- | --- |
| HTTP 2xx and `{"type":"success","message":"<request_id>"}` **[VERIFY exact shape]** | `{ id: <request_id>, date: new Date().toISOString() }` |
| HTTP 2xx and `{"type":"error","message":"..."}` | throw `Error("MSG91 request failed: <message>")` |
| HTTP 401 / 4xx / 5xx (axios throws) | let it propagate, or rethrow with MSG91's `message` when present. The worker marks the step failed |
| Timeout (`PROVIDER_HTTP_TIMEOUT_MS`) | propagate. Do not retry in the provider |

### 6.3 Error mapping (what the Novu activity feed should show)

| Situation | Where it surfaces | Message shown |
| --- | --- | --- |
| No `templateId` resolved | Provider, before any HTTP call | `MSG91 requires a Flow template ID. Set overrides.providers['msg91-sms'].templateId (or customData.templateId) on the SMS step.` |
| Invalid or disabled auth key | MSG91 API response **[VERIFY: HTTP status, and code 401 vs 418 "IP not whitelisted"]** | `MSG91 request failed: <MSG91 message>` |
| Template ID unknown or not approved | MSG91 API response **[VERIFY]** | same pattern |
| Variable mismatch, DLT template mismatch, header not linked, DND | **MSG91 delivery report (async)**, not the API | Not visible in Novu v1. The docs page explains this and links MSG91's DLT failure-reasons page |
| Insufficient balance / route issue | MSG91 API or delivery report **[VERIFY]** | pass-through |

Error messages must never include the auth key or full phone number.

### 6.4 Credentials (integration store form)

| Key (`CredentialsKeyEnum`) | Display name | Required | Notes |
| --- | --- | --- | --- |
| `ApiKey` | Auth Key | yes | MSG91 dashboard, under the authkey section |
| `From` | Sender ID (DLT header) | **no** | Do not spread `smsConfigBase` (it marks `From` as required). Define a local optional `From`. **[VERIFY]** that the dashboard accepts an SMS integration without `from` |

There are no new `CredentialsKeyEnum` values and no new shared types beyond the provider ID.

### 6.5 Files touched (mirrors merged PR #11937, Ruach SMS)

1. `packages/providers/src/lib/sms/msg91-sms/msg91-sms.provider.ts` (new)
2. `packages/providers/src/lib/sms/msg91-sms/msg91-sms.provider.spec.ts` (new)
3. `packages/providers/src/lib/sms/index.ts` (export)
4. `packages/shared/src/types/providers.ts` (`SmsProviderIdEnum.Msg91Sms = 'msg91-sms'`)
5. `packages/framework/src/shared.ts` (same enum, framework copy)
6. `packages/framework/src/schemas/providers/sms/index.ts` (`'msg91-sms': genericProviderSchemas`)
7. `packages/shared/src/consts/providers/credentials/provider-credentials.ts` (`msg91Config`)
8. `packages/shared/src/consts/providers/channels/sms.ts` (store entry, `docReference`, `logoFileName`)
9. `libs/application-generic/src/factories/sms/handlers/msg91-sms.handler.ts` (new) plus `handlers/index.ts`
10. `libs/application-generic/src/factories/sms/sms.factory.ts` (register handler)
11. `apps/dashboard/public/images/providers/light/square/msg91-sms.svg` (logo. Use MSG91's official brand asset; check its usage terms)
12. `docs/platform/integrations/sms/msg91.mdx` plus `docs/docs.json` nav entry

Folder naming: Novu's guide says to use the bare vendor name, adding a channel suffix only for multi-channel vendors. MSG91 also sells WhatsApp, email and voice, so use the suffixed form everywhere (`brevo-sms/`, `azure-sms/` and `ruach-sms/` are the precedents): provider ID `msg91-sms`, folder `msg91-sms/`, files `msg91-sms.provider.ts` and `msg91-sms.handler.ts`.

## 7. Docs

`novuhq/docs` is **archived** (verified 2026-12-17). Integration docs now live in the monorepo under `docs/platform/integrations/sms/*.mdx`; Ruach's page is there and registered in `docs/docs.json`. So the docs ship **in the same PR**, not as a separate one.

The `msg91.mdx` page should cover:

- Prerequisites: DLT registration, PE ID mapped to sender ID in MSG91, Flow template created and approved.
- Creating the integration (Auth Key, optional Sender ID).
- Setting `templateId` and `variables` on the SMS step (dashboard step overrides plus Node `@novu/api` trigger example).
- A clear note that **the SMS step's content is not sent**, and why (DLT exact-match).
- A clear note that DLT failures appear in MSG91 delivery reports, not in Novu, with a link to MSG91's DLT failure-reasons page.
- The same multi-subscriber caveat the Gupshup docs carry: trigger-level overrides apply to every subscriber.

## 8. Test plan

Unit tests live in `msg91-sms.provider.spec.ts` and run with vitest. I'll use **nock** against `https://control.msg91.com`. The repo already uses nock with `createProviderHttpClient` in `provider-http.client.spec.ts`, `mailgun.provider.spec.ts` and `twilio.provider.auth.spec.ts`, and nock asserts the real wire format (headers plus JSON body), which `vi.mock('axios')` does not. If reviewers prefer the `vi.mock('axios')` style used by Ruach and CM.com, switching is cheap.

| # | Case | Assertion |
| --- | --- | --- |
| 1 | Happy path | POST `/api/v5/flow` with header `authkey: test-key`, body `{ template_id, recipients: [{ mobiles: '919876543210', name: 'Asha' }] }`. Returns `{ id: '<request_id>', date: ISO }` |
| 2 | `+91 98765-43210` input | `mobiles` normalised to `919876543210` |
| 3 | `templateId` via `customData` only | used |
| 4 | `templateId` in both override and `customData` | provider override wins |
| 5 | Missing `templateId` | rejects with the documented message, and **no HTTP call** (`nock.isDone()` with no interceptor consumed / `nock.disableNetConnect()`) |
| 6 | `from` set in options vs credentials | `sender` = `options.from` first, then `credentials.from`, else omitted |
| 7 | Optional flags (`shortUrl`, `realTimeResponse`) | present only when set |
| 8 | 200 + `{ type: 'error', message: 'Invalid template' }` | rejects with `MSG91 request failed: Invalid template` |
| 9 | 401 + JSON body | rejects, MSG91 message surfaced, auth key not in the error string |
| 10 | `_passthrough.body` | merged into the request (contract of `BaseProvider.transform`) |
| 11 | Timeout (`nock(...).delay(...)` past the client timeout) | rejects, exactly one request (no hidden retry) |
| 12 | `variables` keys keep their casing | `##OTP##` vs `##otp##` must survive. Watch the casing transform (see the IMPLEMENTATION_SKETCH casing note) |

Other checks:

- `pnpm run test:providers` is green, and the Biome lint (`pnpm lint`) is clean.
- **Manual end-to-end check (expected by maintainers):** on #11937 the maintainer asked for "video/screenshots of the working integration". So run Novu locally (`docs/community/run-in-local-machine.mdx`), create the integration, trigger a workflow to a real Indian number using a real DLT-approved Flow template, and capture: integration form, activity feed success, the MSG91 dashboard log line, and the received SMS. Redact the number.
- Bot review: #11937 was reviewed by `greptile-apps` before the human approval. Answer every bot comment.

## 9. Acceptance criteria

- [ ] MSG91 appears in the integration store with logo, display name "MSG91", the two credential fields and a working docs link.
- [ ] A workflow with an SMS step that sets `templateId` and `variables` delivers a DLT-compliant SMS to an Indian number (screenshots or video in the PR).
- [ ] Missing `templateId` fails the step with the documented message. No HTTP call is made.
- [ ] MSG91 `type: "error"` and non-2xx responses fail the step with MSG91's message, and never leak secrets.
- [ ] All 12 unit tests pass; `pnpm run test:providers` and lint are green; the PR's CI checks are green.
- [ ] The file set matches the #11937 pattern (section 6.5), including the framework enum and schema.
- [ ] The docs page is merged in the same PR and linked from `docs.json`.
- [ ] The PR references and closes #4177, and credits #7693 as prior art.

## 10. Phase 2: an Indian WhatsApp BSP provider

### What Novu already has

- `chat/whatsapp-business`: Meta **Cloud API** directly (`graph.facebook.com`, bearer token plus phone number ID), with template and text modes.
- `sms/gupshup`: SMS only. Gupshup's WhatsApp API is not in Novu.

### Candidates (checked against public docs, 2026-12-17)

| | **Interakt** | **AiSensy** |
| --- | --- | --- |
| Send endpoint | `POST https://api.interakt.ai/v1/public/message/` | `POST https://backend.aisensy.com/campaign/t1/api/v2` |
| Auth | `Authorization: Basic <API key>` header | `apiKey` **in the JSON body** |
| Message model | `type: "Template"` plus `template { name, languageCode, headerValues, bodyValues, buttonValues }`, which maps directly onto the WhatsApp template model | Must first create a **"Live API campaign" per template** in the AiSensy UI, then send `campaignName`, `destination`, `userName`, `templateParams` |
| Side effects | none documented | Creates a contact for unknown numbers; `userName` is required |
| Phone format | `countryCode` plus `phoneNumber` as separate fields | single `destination`, defaults to +91 |
| Response | `{ result: true, id: "<message id>" }` | `{ success: "true", submitted_message_id }` |
| Correlation | `callbackData` (≤512 chars) echoed in webhooks, so it could carry Novu's message ID | none documented in the API |
| Plan gating | Public API **not on Starter**; Growth (300 req/min) or Advanced (600 req/min) | paid plan plus conversation credits |

### Recommendation: Interakt, but only if a maintainer agrees first

- **Interakt over AiSensy.** Interakt's API is template-native and stateless: name, language and values per request, which is the same mental model as Novu's existing WhatsApp template mode. AiSensy puts a UI-managed "API campaign" object between the caller and the template. Every new Novu workflow would need a manual campaign set up in AiSensy, and sends create CRM contacts as a side effect. That is a poor fit for a notification-infrastructure abstraction. Interakt also uses header auth (secrets stay out of the body) and `callbackData`, which allows delivery-status webhooks later.
- **The honest value is moderate, not high.** Anyone who can get Cloud API credentials should use Novu's existing `whatsapp-business` provider: it is free of BSP markup and already merged. The real audience is Indian SMBs whose WhatsApp Business Account was onboarded through, and is operated inside, a BSP. They live in Interakt's dashboard and don't hold a Cloud API token. That is a real segment (D2C and F&B especially), but it is narrower than MSG91's.
- **Risks:** the API is paywalled (Growth+), so I'd need a paid sandbox or a cooperating Interakt customer to demo it. The phone number must be split into `countryCode` and `phoneNumber` (Novu stores E.164), which is solvable but needs a parsing decision. Maintainers may not want BSP wrappers over a channel they already support.
- **Decision rule:** after MSG91 is merged, open a short proposal issue ("Interakt WhatsApp chat provider for India BSP users"). Build only if a maintainer gives a positive signal. If nobody responds within about 3 weeks, don't build it; put the time into delivery-report webhooks for MSG91 instead (higher value, same skills).

## 11. Milestones

| # | Milestone | Effort |
| --- | --- | --- |
| M0 | Comment on #4177 with the design summary and content-mode question; wait for go-ahead or assignment | 1 day of my time, then up to 1 week of waiting |
| M1 | Provider, tests and wiring (section 6.5), local green | 2–3 evenings |
| M2 | Local Novu end-to-end with a real MSG91 account, screenshots | 1–2 evenings (DLT setup needs a registered entity. **[VERIFY]** I can use an existing employer or test entity with permission, or MSG91's trial) |
| M3 | Docs page, PR opened, bot review addressed | 1 evening |
| M4 | Human review loop until merge | 1–4 weeks elapsed. Recent provider PRs merged quickly once complete: #11937 Ruach opened 2026-07-14, merged 07-22 (8 days); #10531 CM.com opened 2026-03-30, merged 03-31 (1 day); #9380 iSendPro opened 2025-10-21, merged 11-09 (19 days). Budget for the slow end |
| M5 (optional) | MSG91 delivery-report webhook (`parseEventBody`) | 1 week |
| M6 (optional) | Interakt proposal, then build if approved | 1–2 weeks |

## 12. Open questions for maintainers (ask in the #4177 comment)

1. **Content mode.** Is Flow-only (template ID plus variables, content not sent) acceptable for v1? Or would you rather the provider also support a "text mode" through MSG91's DLT text API (`content` plus `DLT_TE_ID`), so Novu's SMS editor works directly?
2. **Override surface.** Should the preferred path be `overrides.providers['msg91-sms']` (layered: trigger, workflow, step) or `customData` (the Gupshup precedent)? I plan to support both, with provider overrides winning.
3. **Sender optional.** Is it OK for an SMS provider's `From` credential to be optional?
4. **Gupshup DLT keys (side observation).** The docs pass `dltTemplateId` through provider overrides, but the provider reads `customData.dltTemplateId`, and provider overrides are snake_cased into the body (`dlt_template_id`). Is that path working as documented? **[VERIFY before raising]**. If it's a real bug, it's a separate small issue or PR.
