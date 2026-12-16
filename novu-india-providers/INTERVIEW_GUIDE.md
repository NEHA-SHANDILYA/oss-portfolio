# Interview guide: Novu MSG91 provider contribution

How I'll talk about this work in interviews. The answers are short on purpose; the detail lives in `PRD.md` and `IMPLEMENTATION_SKETCH.md`. Update the "status" lines once the PR is actually open or merged. **Never claim a merge that hasn't happened.**

---

## 30-second pitch

> "Novu is an open-source notification platform with about 40k GitHub stars. It had no MSG91 provider, even though MSG91 is one of India's most-used SMS gateways and the feature request had been open since 2023. An earlier PR died unreviewed. I took it on, but I started by asking the maintainers two design questions, because India's DLT rules mean you can't just send free text: every SMS has to match a pre-registered template. So the provider sends a template ID plus variables, fails fast when the template ID is missing, and I proved it end to end with a real DLT-approved send."

Status line (update me): *PR not yet opened / opened on DATE (#NNNN) / merged on DATE.*

## Two-minute story (STAR)

- **Situation.** At uEngage I build Prism, a loyalty and CRM platform for F&B brands, which depends on WhatsApp, SMS and push messages reaching Indian guests. Indian SMS has a regulatory layer (TRAI DLT) that most global tools treat as an afterthought. Novu supported Gupshup, but not MSG91.
- **Task.** Add an upstream-quality MSG91 provider to Novu, and get it *merged*. A previous attempt (#7693) had been closed as stale without anyone reviewing it.
- **Action.**
  1. Read the stale PR and the most recently merged SMS provider (Ruach, #11937) side by side, and listed what had changed in the codebase since: a shared HTTP client with a mandatory timeout, a framework enum, a new logo path, and a new docs location.
  2. Found the real design problem: Novu's SMS step is built around rendered text, but DLT requires an exact template match. I chose to send a template ID plus variables, taken from Novu's existing layered provider overrides (no new core concepts), with a loud failure if the template ID is missing.
  3. Asked the maintainers about it *before* writing code, posting a design summary on the issue.
  4. Wrote nock tests against the real wire format, including "no HTTP call when misconfigured" and "timeout without hidden retry".
  5. Recorded an end-to-end proof, because that is what the maintainers asked for on the last merged provider.
- **Result.** *(Fill in honestly.)* For example: merged in N days, or still under review with feedback addressed. What I'd point to either way: a provider that won't silently send non-compliant SMS, and a review history that shows I can work inside someone else's conventions.

## Likely questions and my answers

### Provider abstraction and design

**1. How does Novu's provider abstraction work, and where does your code sit?**
Each channel has an interface in `@novu/stateless` (`ISmsProvider.sendMessage(options, bridgeProviderData)`). A provider class extends `BaseProvider`, which merges three layers of data: trigger data, known bridge data (casing-transformed to the vendor's style), and raw `_passthrough`. A *handler* in `application-generic` maps stored integration credentials to the provider constructor, and the `SmsFactory` picks the handler by provider ID. The shared package declares the ID, credential form and store entry, and the framework package has a typed copy of the enum plus a schema. My code is one provider, one handler, and the wiring; nothing in the worker changes.

**2. Why not just reuse the SMS `content` field as the template ID, like the earlier PR did?**
Because it changes the meaning of a field every Novu user already understands, and the dashboard editor would show a template ID as if it were message text. Provider overrides already exist for vendor-specific data. They layer by trigger, workflow and step, so a template ID can be set once per step. Being explicit costs a little, and it saves every future user from a confusing contract.

**3. What happens to the message body the author wrote in Novu?**
In Flow mode it isn't sent, and the docs say so plainly. I raised "text mode" (MSG91's legacy text API with a DLT template ID) as an open question for the maintainers rather than adding it on my own: it depends on endpoints whose long-term support I couldn't confirm, and the text would still have to match the DLT template character for character.

**4. Why did you pull `templateId` and `variables` out *before* calling `transform()`?**
`transform()` deep-renames bridge data into the vendor's casing (snake_case here). Template variable names must match the `##var##` names in the MSG91 template exactly. If `OTP` became `otp`, or `orderId` became `order_id`, MSG91 would substitute nothing and the DLT scrubber would reject the message, with no error at send time. So the keys I own are handled explicitly, and only the unknown remainder goes through `transform`.

### Reliability: retries, idempotency, timeouts

**5. Should the provider retry on failure?**
No, and Novu's shared HTTP client deliberately doesn't either: a send isn't idempotent, so retrying after a timeout can deliver the same OTP twice. MSG91's Flow API has no idempotency key that I found. Retries belong one level up, in the worker's job retry policy, where Novu can see the whole step state. My test asserts that exactly one request is made on timeout.

**6. What does a 200 from MSG91 actually guarantee?**
Only that MSG91 accepted the request. DLT scrubbing, header and template matching, DND checks and the operator's delivery all happen afterwards. Those failures show up in delivery reports, not in the API response. That's why delivery-report webhooks are my first follow-up: Novu has `getMessageId` and `parseEventBody` hooks for exactly that.

**7. How do you surface errors without leaking secrets?**
Missing configuration fails before any network call, with an actionable message. API-level errors are rethrown as `MSG91 request failed: <vendor message>`. I never interpolate the authkey or the full phone number, and `AGENTS.md` lists credentials-in-logs as a sensitive spot reviewers check.

### DLT and India-specific knowledge

**8. Explain DLT to someone outside India in a minute.**
Since 2020, India's telecom regulator has required commercial SMS senders to register on operator-run blockchain ledgers ("DLT"). Each business registers as a Principal Entity, registers its sender headers (usually 6 characters, now with a category suffix such as `-T` or `-P`), and gets each message template approved. Every SMS must carry the entity ID and template ID, and the text must match the template apart from the variables. Anything that doesn't match is dropped by the operator's scrubber. For a developer, that means templates are infrastructure, not copy.

**9. How does MSG91 map onto DLT, and what does that mean for the API?**
The customer links their PE ID to a sender ID once in MSG91, then creates an MSG91 template that points to the DLT template ID. The API call carries only MSG91's template ID plus variables; MSG91 attaches the DLT IDs. So the integration's credential is just an authkey, and the per-message input is template ID plus variables. That's why those two fields are the centre of the design.

**10. Transactional vs promotional: does it matter here?**
Yes, operationally. Promotional SMS is blocked for DND-registered numbers and limited to certain hours; transactional (OTPs, order updates) is not. With Flow, the route is set on the MSG91 template, not per call, so the provider doesn't expose it. I'd mention this in the docs so nobody tries to send marketing through a transactional template, which is a compliance problem, not a code problem.

### Testing third-party APIs

**11. How do you test a provider without hitting the real API?**
With nock at the HTTP layer, so the test asserts the exact URL, headers and JSON body that would go over the wire, and `disableNetConnect()` makes accidental real calls fail. The repo uses both nock and `vi.mock('axios')`. Mocking axios only proves I called a function; nock proves the request is correct. I pair that with one manual end-to-end send, because mocks only encode what I *believe* the vendor does. The real response bodies are what I verify against before un-drafting.

**12. How do you keep mocks honest over time?**
Record real responses (success, bad key, bad template) once, with secrets stripped, and use those as fixtures. Keep a short verification checklist in the PR and re-run the manual send when the vendor changes its API version. Contract-testing a vendor isn't really possible from outside, so I keep the surface I depend on small: one endpoint and three response fields.

### Open-source etiquette

**13. Why comment on the issue first instead of just opening a PR?**
Because the most expensive thing in OSS is maintainer attention. A short design comment lets them say "no" or "do it differently" in 30 seconds, instead of reviewing 200 lines built on a wrong assumption. It also deals with the stale assignee politely: I ask, I don't take over.

**14. The previous PR went stale. What did you do differently to get yours merged?**
Discussed the design first; matched the latest merged provider file for file; followed the team's own PR format (What / Why / Visual / Verification / TesterArmy plan); attached the proof video they asked for last time; answered bot reviews within a day; rebased regularly; and pinged once politely after a week, through the channel they prefer, rather than pinging individuals.

**15. A reviewer asks you to change something you disagree with. What do you do?**
If it's style or convention, I just change it; it's their codebase. If it affects behaviour (for example, they want the provider to retry), I explain the risk with a concrete scenario (duplicate OTPs), offer an alternative, and accept their decision. Either way I reply in the thread and say which commit fixed it.

**16. Would you build the WhatsApp BSP provider next?**
Only if a maintainer wants it. Novu already talks to Meta's Cloud API directly, so a BSP wrapper only helps businesses whose WhatsApp account lives inside a BSP like Interakt. That's a real but narrow group. I compared Interakt and AiSensy: Interakt's API is template-native and stateless, while AiSensy requires a dashboard "campaign" per template and creates contacts as a side effect. So Interakt is the right one, *if* any, and I'd propose it in an issue before writing code.

## Questions I can ask the interviewer

- "How do you handle vendor-specific compliance (DLT, 10DLC, sender registration) in your notification stack today?"
- "Do your providers retry at the HTTP layer or at the job layer?"
- "How do you test integrations with third-party APIs: recorded fixtures, sandbox accounts, or contract tests?"

## Things I must not say

- That the PR is merged, before it is.
- That I have production MSG91 experience at a named employer, unless that is true and the employer has cleared it.
- Any customer data, authkeys, or phone numbers from the proof video.
