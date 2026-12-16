# Contribution plan: MSG91 SMS provider for Novu

This is the step-by-step plan from "nothing" to "merged". It is written for me, Neha Shandilya, and is safe to follow in order. **Nothing in this file has been executed yet.** No comment has been posted, the fork already exists, and no branch has been pushed.

Repo facts behind this plan (checked 2026-12-17 against `novuhq/novu@next`):

- `CONTRIBUTING.md`: Node **v24.24.0**, MongoDB, Redis, `npm run setup:project` after cloning a fork. Every feature or fix must be tested by unit specs. Biome is the linter and formatter.
- `docs/community/add-a-new-provider.mdx`: create the provider by hand, add the logo to `apps/dashboard/public/images/providers/light/square/`, run `pnpm run setup:project` and `pnpm run test:providers`.
- Root `package.json`: `"setup:project": "npx --yes pnpm@11.28.2 i && node scripts/setup-env-files.js && pnpm build"`, `"test:providers"`, and `"lint": "biome lint --changed --since=origin/next ..."`.
- `.github/workflows/conventional-commit.yml` ("Lint PR title"): Conventional Commits with **scope required**. Scopes are the pnpm workspace package names without `@novu/`, plus `docs`. The `fixes NV-XXX` Linear suffix is enforced **only for team members**, so I don't need one as an external contributor.
- `.agents/skills/novu-pr/SKILL.md`: the format the team uses for PR bodies (What / Why / Visual / Verification & proof / TesterArmy plan). It says it takes priority over the repo's PR template. I'll use it; matching the team's own format is an easy way to signal care.
- `AGENTS.md`: the trigger → worker → provider path is the **hot path** (once per subscriber per step), so add no DB or cache I/O there. Credentials must never reach logs or responses.
- The `enterprise/` code is a private submodule (`.source` → `novuhq/packages-enterprise`). I won't touch it and won't need it.

---

## Step 0: Before touching code (day 1)

1. Re-read #4177 and #7693 once more, in case anything changed since 2026-12-17:
   ```bash
   gh issue view 4177 --repo novuhq/novu --comments
   gh pr list --repo novuhq/novu --search "msg91" --state all
   ```
   If someone has an open MSG91 PR, **stop** and offer to review or help there instead.
2. Post the comment below on #4177. The issue is still assigned to `shivam-jainn`, who has been inactive since 2023. The last activity on the issue was a July 2024 request for an update. Ask politely rather than assume.

### Draft comment for #4177

> Hi team, I'd like to pick this up if it's still wanted. It looks like the assignment from 2023 has gone quiet, and #7693 was closed as stale without a review.
>
> I'm a Node.js developer in India and have built WhatsApp, SMS and push integrations in production, so I'm familiar with the DLT constraints. My plan, modelled on the recent Ruach SMS provider (#11937):
>
> - Provider `msg91-sms` using MSG91's **Flow API v5** (`POST /api/v5/flow`, `authkey` header), which is the DLT-compliant path for Indian numbers.
> - The **template ID and variables** come from `overrides.providers['msg91-sms']` (step, workflow or trigger), falling back to `customData`, as with Gupshup's `dltTemplateId`. If there's no template ID, the step fails with a clear message before any HTTP call.
> - Uses `createProviderHttpClient` (timeout, no retry), handles MSG91's `type: "error"` responses, normalises phone numbers, and never logs the authkey.
> - Credentials: Auth Key (required) and Sender ID (optional, only used for "FromAPI" flows).
> - Unit tests with nock, the provider docs page in `docs/platform/integrations/sms/`, and a screen recording of a real DLT-approved send.
>
> Two quick questions before I start:
> 1. Is a **template-only** provider OK for v1? With DLT the SMS body must match a registered template exactly, so the Novu step content wouldn't be sent. Or would you prefer I also support MSG91's text API with `DLT_TE_ID`?
> 2. Is an **optional** `From` credential acceptable for an SMS provider?
>
> If this sounds good, could you assign it to me? I'd aim to open a PR within a week of the go-ahead. Thanks!

3. **Wait up to about 5 working days.** If a maintainer answers, follow their answers (update the PRD). If there's no answer, start anyway. Novu accepts provider PRs without formal assignment (Ruach, CM.com and iSendPro all merged). Link the comment from the PR.

## Step 1: Fork and environment (day 1–2)

The fork already exists: `github.com/NEHA-SHANDILYA/novu`.

```bash
# clone the fork, add upstream, sync next
git clone git@github.com:NEHA-SHANDILYA/novu.git
cd novu
git remote add upstream https://github.com/novuhq/novu.git
git fetch upstream
git checkout next
git reset --hard upstream/next        # the fork's next mirrors upstream; my work never lives on next
git push origin next --force-with-lease  # only if the fork's next is behind

# toolchain
nvm install 24.24.0 && nvm use 24.24.0   # matches CONTRIBUTING.md and .nvmrc  [VERIFY .nvmrc value]
npm run setup:project                     # pnpm@11.28.2 install, env files, full build (slow the first time)
```

If `git clone` tries to fetch the private enterprise submodule, skip it. Submodules aren't initialised unless you pass `--recurse-submodules`; don't pass it.

Running the full app locally (only needed for the manual proof in Step 5) also needs MongoDB and Redis; follow `docs/community/run-in-local-machine.mdx`.

## Step 2: Branch (day 2)

```bash
git checkout -b feat/providers-msg91-sms upstream/next
```

Naming rationale: the repo's auto-fix step parses `^[a-zA-Z]+-[0-9]+` at the start of a branch name as a Linear ticket (for team members only). `feat/...` can't be mistaken for one, and it says what the branch is.

## Step 3: Implement (day 2–4)

Follow `IMPLEMENTATION_SKETCH.md`. Do the files in this order, so each step compiles:

1. `packages/shared/src/types/providers.ts` → enum value
2. `packages/framework/src/shared.ts` → enum value; `packages/framework/src/schemas/providers/sms/index.ts` → schema entry
3. `packages/shared/.../credentials/provider-credentials.ts` → `msg91SmsConfig`
4. `packages/shared/.../channels/sms.ts` → store entry
5. `packages/providers/src/lib/sms/msg91-sms/msg91-sms.provider.ts` and `.spec.ts`; export from `sms/index.ts`
6. `libs/application-generic/.../handlers/msg91-sms.handler.ts`, `handlers/index.ts`, `sms.factory.ts`
7. `apps/dashboard/public/images/providers/light/square/msg91-sms.svg` (official MSG91 logo, square, light)
8. `docs/platform/integrations/sms/msg91.mdx` and `docs/docs.json` nav entry (next to `ruach-sms`)

Local loop:

```bash
pnpm --filter @novu/providers test          # fast loop on the provider spec  [VERIFY package filter name]
pnpm build                                  # AGENTS.md: rebuild after changes under packages/
pnpm run test:providers                     # all provider specs
pnpm lint                                   # biome on files changed since origin/next
npx biome check --write <changed files>     # autofix formatting if lint complains
```

## Step 4: Commits

Commits follow Conventional Commits with a workspace-package scope, matching recent history on `next` (for example `feat(providers): add CM.com SMS provider`, `feat(providers): add Ruach SMS provider integration and configuration`). Keep them small and reviewable:

```
feat(shared): add msg91-sms provider id and credentials config
feat(framework): register msg91-sms provider schema
feat(providers): add MSG91 SMS provider
feat(application-generic): add MSG91 SMS handler to the sms factory
feat(dashboard): add MSG91 logo to the integration store
docs(docs): add MSG91 SMS integration guide
```

The scopes have to be real package names. **[VERIFY]** them with `pnpm m ls --json --depth=-1 | grep name`. The PR is squash-merged with the PR title, so commit granularity matters for review, not for history.

**PR title** (this is the one that's linted):

```
feat(providers): add MSG91 SMS provider
```

Multi-scope titles (`feat(providers,shared): ...`) appear in history too, but Ruach and CM.com both used `providers` alone, so I'll do the same.

## Step 5: Manual proof (day 4–5)

Maintainers ask for it. On #11937, `scopsy`'s only request before approving was: "could you please attach video/screenshots of the working integration?"

1. Run Novu locally (API, worker, dashboard).
2. Create an MSG91 integration in the dashboard: Auth Key, optionally a Sender ID.
3. Create a workflow with an SMS step and set provider overrides `{ "templateId": "...", "variables": { ... } }`.
4. Trigger it to my own Indian number with a real DLT-approved Flow template. Use my own MSG91 account and DLT entity, or an employer test entity **only with written permission**. **[VERIFY]** what account I can use.
5. Record one short video showing: integration form, then trigger, then the activity feed success with the MSG91 request ID, then the MSG91 dashboard log, then the received SMS. **Redact** the phone number, authkey and any customer data.

Also capture the negative path: no template ID shows the clear error in the activity feed.

## Step 6: Open the PR (day 5)

```bash
git fetch upstream && git rebase upstream/next   # fresh base right before pushing
git push -u origin feat/providers-msg91-sms
gh pr create --repo novuhq/novu --base next --head NEHA-SHANDILYA:feat/providers-msg91-sms \
  --title "feat(providers): add MSG91 SMS provider" --body-file pr-body.md
```

(Open it as a **draft** first if any `[VERIFY]` item is still open; mark it ready once they're all resolved.)

### PR description template (novu-pr format, under about 400 words)

~~~markdown
## What

Adds MSG91 as an SMS provider (`msg91-sms`). It sends through MSG91's Flow API v5 using a template ID and
variables set in the SMS step's provider overrides. Closes #4177.

## Why

Before: Indian teams on MSG91 could not use Novu for SMS without a self-hosted relay, because Indian DLT rules
require every message to match a pre-registered template. Now: they add their MSG91 Auth Key, set the Flow
template ID on the SMS step, and Novu sends DLT-compliant SMS alongside their other channels.
Prior attempt #7693 was closed as stale; this version is a fresh implementation: it uses `createProviderHttpClient`,
handles errors, normalises phone numbers, and keeps the SMS body field unchanged.

## Visual

```mermaid
flowchart LR
  T[Trigger] --> W[Worker: SMS step]
  W -->|templateId + variables from overrides| P[Msg91SmsProvider]
  P -->|POST /api/v5/flow, authkey header| M[MSG91]
  M -->|request_id| P
  M -.->|DLT scrub + delivery| H[Handset]
```

## Verification & proof

<video or GIF: integration form → trigger → activity feed → received SMS, all secrets redacted>

- Unit: happy path, phone normalisation, override precedence, missing template ID (no HTTP call), `type:error`
  body, non-2xx, passthrough merge, timeout without retry
- Manual: real DLT-approved template delivered to an Indian number from a local Novu
- `pnpm run test:providers` and `pnpm lint` pass locally

## TesterArmy plan

1. Go to Integrations and open the integration store.
2. Find MSG91 under SMS and check that the logo and docs link show.
3. Open it and check the Auth Key (required) and Sender ID (optional) fields.
4. Fill in test values and create the integration; check that it saves.
(Sending is not testable on the box without a real MSG91 account and DLT template.)
~~~

## Step 7: Review loop: how not to end up like #7693

#7693 died because nobody engaged with it for months and then the stale bot closed it. Several things contributed:

- **No discussion first.** It reused the SMS body field as the template ID, which is a design choice a reviewer would want to question. → I start with the #4177 comment and the two design questions.
- **Empty description.** "New Sms Provider, Closes #4177", with no proof and no tests beyond `toHaveBeenCalled`. → Full novu-pr body, video proof, 12 test cases.
- **Built on an older layout.** It used `apps/web/...` logo paths and missed the framework enum. → I mirror #11937 exactly and rebase on `next` right before opening.
- **Nobody followed up.** → I follow the cadence below.

Cadence after opening:

| When | Action |
| --- | --- |
| Within 24 h of any bot review (greptile-apps, DeepSource, CodeRabbit if present) | Answer every comment: fix it, or reply with a reason. Resolve threads only after the fix is pushed |
| Within 24 h of a human review | Same. Push fixes as **new commits** (don't force-push during review; it makes re-review harder). Reply "Fixed in `<sha>`" |
| CI red | Fix before asking for review. If a failure is unrelated (flaky e2e), say so with a link to the failing job |
| Day 7 with no human review | One short, polite comment on the PR: "Friendly ping: rebased on latest `next`, all checks green, proof video attached. Happy to adjust anything." |
| Day 14 | Ask once on the Novu Discord `#contributors` channel (**[VERIFY]** channel name), linking the PR. Don't ping individuals on GitHub |
| Every 2 weeks while open | Rebase on `next` so conflicts never pile up in `providers.ts` / `sms.ts` / `sms.factory.ts` (append-only lists conflict often) |
| Stale label appears | Comment immediately with a status update; that resets the stale timer |

Etiquette:

- Credit prior art: "Thanks to `@usr3` for the earlier attempt in #7693." (They are a real GitHub user, so the mention will notify them. Keep it or drop it, but decide deliberately.)
- Keep the PR scoped to MSG91 only. If I spot the Gupshup `dltTemplateId` casing question, open a **separate** issue after I've verified it.
- Don't argue style; adopt the reviewer's preference.

## Step 8: After merge

1. Update `oss-portfolio/README.md` and `VERIFICATION.md` with the merged PR link and date.
2. Add one line to the CV: "Contributed the MSG91 SMS provider to Novu (40k★ notification infrastructure), with DLT-compliant template sending, nock-tested."
3. Optional follow-ups (separate PRs): MSG91 delivery-report webhook (`getMessageId` / `parseEventBody`); then the Interakt proposal (see PRD section 10).
