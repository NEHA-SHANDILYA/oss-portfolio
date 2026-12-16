# Implementation sketch: `msg91-sms` provider for Novu

This sketch is modelled on `packages/providers/src/lib/sms/ruach-sms/ruach-sms.provider.ts` (merged in #11937) and `cm-telecom.provider.ts` (#10531), as they appear on `next` on 2026-12-17. It is **not** code to paste blindly. Every `// VERIFY:` comment needs a check against the live MSG91 API or the current Novu source before the PR is opened.

## What changed since PR #7693, and what this sketch does differently

| #7693 (stale, unreviewed) | This sketch | Why |
| --- | --- | --- |
| Used `options.content` **as the template ID** | Template ID comes from provider overrides or `customData`; `content` is not sent | Overloading the SMS body field would confuse every Novu user and reviewer |
| Raw `axios.create` | `createProviderHttpClient()` | Required pattern now: mandatory timeout, deliberately no retry (see `utils/http/provider-http.client.ts`) |
| No error handling: any 200 counted as success | Checks `data.type === 'error'` and missing request ID | MSG91 can return 200 with an error body **[VERIFY]** |
| `mobiles: '+91…'` passed through | Normalises to digits only | MSG91 expects a country code without `+` |
| `CAMEL_CASE` casing on a snake_case API | `SNAKE_CASE`, with known keys extracted before `transform` | `transform` deep-renames bridge keys, which would mangle template variable names |
| Logo in old `apps/web/...` path, PNG mismatch | `apps/dashboard/public/images/providers/light/square/msg91-sms.svg` | Current location per the add-a-provider guide and #11937 |
| Missed `packages/framework` enum and schema | Included | `satisfies Record<SmsProviderIdEnum, …>` would fail the type check without it |
| Credentials spread `ApiURL` | Only `ApiKey` plus optional `From` | Smaller surface; tests use nock |
| Only `toHaveBeenCalled` asserted | 12 nock cases (see PRD section 8) | Proves the wire format |

## 1. Provider: `packages/providers/src/lib/sms/msg91-sms/msg91-sms.provider.ts`

```ts
import { SmsProviderIdEnum } from '@novu/shared';
import { ChannelTypeEnum, ISendMessageSuccessResponse, ISmsOptions, ISmsProvider } from '@novu/stateless';
import { BaseProvider, CasingEnum } from '../../../base.provider';
import { createProviderHttpClient } from '../../../utils/http';
import { WithPassthrough } from '../../../utils/types';

/** Keys the provider reads itself, so they never go through the casing transform. */
type Msg91KnownOverrides = {
  templateId?: string;
  variables?: Record<string, string | number>;
  shortUrl?: boolean | '0' | '1';
  shortUrlExpiry?: number;
  realTimeResponse?: boolean | '0' | '1';
};

type Msg91FlowResponse = {
  type?: 'success' | 'error'; // VERIFY: exact field names and values on success and error
  message?: string; // VERIFY: holds the request_id on success, the error text on failure
};

export class Msg91SmsProvider extends BaseProvider implements ISmsProvider {
  id = SmsProviderIdEnum.Msg91Sms;
  channelType = ChannelTypeEnum.SMS as ChannelTypeEnum.SMS;
  protected casing = CasingEnum.SNAKE_CASE; // MSG91 body is mostly snake_case (template_id, short_url)
  // VERIFY: keyCaseObject keeps `realTimeResponse` camelCase if a user passes it via _passthrough-free overrides
  protected keyCaseObject: Record<string, string> = { realTimeResponse: 'realTimeResponse' };

  public static readonly BASE_URL = 'https://control.msg91.com/api/v5/flow'; // VERIFY: trailing slash needed?
  private readonly httpClient = createProviderHttpClient();

  constructor(
    private config: {
      authKey?: string;
      from?: string; // DLT header / sender ID, optional
    }
  ) {
    super();
  }

  async sendMessage(
    options: ISmsOptions,
    bridgeProviderData: WithPassthrough<Record<string, unknown>> = {}
  ): Promise<ISendMessageSuccessResponse> {
    // 1. Pull our known keys out *before* transform(), which deep-snake_cases bridge data
    //    (that would turn a template variable `OTP` or `orderId` into `otp` / `order_id`).
    const { templateId, variables, shortUrl, shortUrlExpiry, realTimeResponse, ...restBridge } =
      bridgeProviderData as WithPassthrough<Msg91KnownOverrides & Record<string, unknown>>;

    // Precedence: provider overrides (step > workflow > trigger, resolved by the worker) > customData.
    const resolvedTemplateId = templateId ?? options.customData?.templateId;
    const resolvedVariables = { ...(options.customData?.variables ?? {}), ...(variables ?? {}) };

    if (!resolvedTemplateId) {
      throw new Error(
        "MSG91 requires a Flow template ID. Set overrides.providers['msg91-sms'].templateId " +
          '(or customData.templateId) on the SMS step.'
      );
    }

    const sender = options.from || this.config.from;

    const payload = this.transform(restBridge, {
      template_id: resolvedTemplateId,
      ...(sender && { sender }), // VERIFY: only honoured when the Flow's sender is "FromAPI"
      ...(shortUrl !== undefined && { short_url: toFlag(shortUrl) }),
      ...(shortUrlExpiry !== undefined && { short_url_expiry: shortUrlExpiry }),
      ...(realTimeResponse !== undefined && { realTimeResponse: toFlag(realTimeResponse) }),
      recipients: [
        {
          mobiles: normalizeMsisdn(options.to),
          ...resolvedVariables, // keys must match ##var## names in the MSG91 template, verbatim
        },
      ],
    });

    let data: Msg91FlowResponse;
    try {
      ({ data } = await this.httpClient.post<Msg91FlowResponse>(Msg91SmsProvider.BASE_URL, payload.body, {
        headers: {
          authkey: this.config.authKey ?? '',
          'Content-Type': 'application/json',
          Accept: 'application/json',
          ...payload.headers,
        },
        params: payload.query,
      }));
    } catch (error) {
      // axios throws on non-2xx. Surface MSG91's message, never the authkey.
      // VERIFY: shape of 401 / 418 (IP whitelist) / 5xx bodies
      const msg91Message = (error as { response?: { data?: Msg91FlowResponse } })?.response?.data?.message;
      if (msg91Message) throw new Error(`MSG91 request failed: ${msg91Message}`);
      throw error;
    }

    if (data?.type !== 'success' || !data.message) {
      throw new Error(`MSG91 request failed: ${data?.message ?? 'unexpected response'}`);
    }

    return {
      id: data.message, // MSG91 request_id. Delivery reports (future webhook PR) key on this
      date: new Date().toISOString(),
    };
  }
}

/** '+91 98765-43210' -> '919876543210'. Does NOT guess a country code. */
function normalizeMsisdn(to: string): string {
  return to.replace(/[^\d]/g, ''); // VERIFY: MSG91 behaviour for 10-digit numbers without 91
}

function toFlag(value: boolean | '0' | '1'): '0' | '1' {
  return value === true || value === '1' ? '1' : '0'; // VERIFY: MSG91 expects string flags
}
```

Things to settle while implementing:

- **Enum member name.** Ruach used `RuachSms = 'ruach-sms'` and CM.com used `CmTelecom = 'cm-telecom'`. Use `Msg91Sms = 'msg91-sms'`, or follow whatever reviewers prefer.
- **`private config` vs a constructor-built client.** CM.com builds the client as a field; WhatsApp Business builds it in the constructor with auth headers. Either works. I keep auth per request so the spec can assert headers easily.
- **Helper placement.** If Biome or the reviewers prefer, move `normalizeMsisdn` and `toFlag` to private methods, as CM.com does with `formatPhoneNumber`.
- **`customData` typing.** It is `Record<string, any>` with a Biome ignore upstream, so don't add new `any`.

## 2. Handler: `libs/application-generic/src/factories/sms/handlers/msg91-sms.handler.ts`

```ts
import { Msg91SmsProvider } from '@novu/providers';
import { ChannelTypeEnum, ICredentials, SmsProviderIdEnum } from '@novu/shared';
import { BaseSmsHandler } from './base.handler';

export class Msg91SmsHandler extends BaseSmsHandler {
  constructor() {
    super(SmsProviderIdEnum.Msg91Sms, ChannelTypeEnum.SMS);
  }

  buildProvider(credentials: ICredentials) {
    this.provider = new Msg91SmsProvider({
      authKey: credentials.apiKey,
      from: credentials.from,
    });
  }
}
```

After that, add `export * from './msg91-sms.handler';` to `handlers/index.ts` (keep it alphabetical; Ruach inserted its line alphabetically) and `new Msg91SmsHandler()` to the `handlers` array in `sms.factory.ts`.

## 3. Shared wiring

```ts
// packages/shared/src/types/providers.ts  (enum SmsProviderIdEnum)
Msg91Sms = 'msg91-sms',

// packages/framework/src/shared.ts  (framework copy of the same enum)
Msg91Sms = 'msg91-sms',

// packages/framework/src/schemas/providers/sms/index.ts
'msg91-sms': genericProviderSchemas,
// VERIFY: whether a typed schema (templateId, variables) is welcome here instead of generic.
// That would make the dashboard step-override editor self-documenting. Ask in the PR, don't assume.

// packages/shared/src/consts/providers/credentials/provider-credentials.ts
export const msg91SmsConfig: IConfigCredential[] = [
  {
    key: CredentialsKeyEnum.ApiKey,
    displayName: 'Auth Key',
    description: 'Your MSG91 authkey',
    type: 'string',
    required: true,
  },
  {
    key: CredentialsKeyEnum.From,
    displayName: 'Sender ID (DLT header)',
    description: 'Optional. Used only when your MSG91 Flow sender is set to "FromAPI"',
    type: 'string',
    required: false, // deliberately NOT ...smsConfigBase (which makes From required)
  },
];

// packages/shared/src/consts/providers/channels/sms.ts  (append to smsProviders)
{
  id: SmsProviderIdEnum.Msg91Sms,
  displayName: 'MSG91',
  channel: ChannelTypeEnum.SMS,
  credentials: msg91SmsConfig,
  docReference: `https://docs.novu.co/platform/integrations/sms/msg91${UTM_CAMPAIGN_QUERY_PARAM}`, // VERIFY: how recent entries build docReference (Ruach links vendor docs)
  logoFileName: { light: 'msg91-sms.svg', dark: 'msg91-sms.svg' },
},
```

## 4. Spec skeleton (nock): `msg91-sms.provider.spec.ts`

```ts
import nock from 'nock';
import { afterEach, beforeAll, describe, expect, it } from 'vitest';
import { Msg91SmsProvider } from './msg91-sms.provider';

const HOST = 'https://control.msg91.com';
const PATH = '/api/v5/flow';

describe('Msg91SmsProvider', () => {
  const provider = new Msg91SmsProvider({ authKey: 'test-auth-key', from: 'NOVUIN' });

  beforeAll(() => nock.disableNetConnect());
  afterEach(() => {
    expect(nock.isDone()).toBe(true); // every interceptor consumed, none left pending
    nock.cleanAll();
  });

  it('sends a Flow request with template and variables', async () => {
    nock(HOST, { reqheaders: { authkey: 'test-auth-key' } })
      .post(PATH, {
        template_id: 'tmpl_123',
        sender: 'NOVUIN',
        recipients: [{ mobiles: '919876543210', name: 'Asha', OTP: '4821' }],
      })
      .reply(200, { type: 'success', message: '3763646c3058373530393832' });

    const res = await provider.sendMessage(
      { to: '+91 98765-43210', content: 'ignored by MSG91' },
      { templateId: 'tmpl_123', variables: { name: 'Asha', OTP: '4821' } }
    );

    expect(res.id).toBe('3763646c3058373530393832');
  });

  it('fails fast without a template ID and makes no HTTP call', async () => {
    await expect(provider.sendMessage({ to: '919876543210', content: 'x' })).rejects.toThrow(
      /requires a Flow template ID/
    );
  });

  it('surfaces a 200 + type:error body', async () => {
    nock(HOST).post(PATH).reply(200, { type: 'error', message: 'Invalid template' });
    await expect(
      provider.sendMessage({ to: '919876543210', content: 'x' }, { templateId: 'bad' })
    ).rejects.toThrow('MSG91 request failed: Invalid template');
  });

  // ...cases 3, 4, 6, 7, 9, 10, 11 from PRD section 8
});
```

Make sure `afterEach(nock.isDone)` doesn't break the "no HTTP call" case: no interceptor is registered there, so `isDone()` is true. **VERIFY** that `nock` 13 intercepts the axios version pinned in `packages/providers` (`axios ^1.18`). The repo's own `provider-http.client.spec.ts` suggests it does.

## 5. Verification checklist (do these before un-drafting)

- [ ] Run a real `curl` against `/api/v5/flow` with my own authkey and a DLT-approved template. Capture the exact success body and the error bodies (bad key, bad template, missing recipients).
- [ ] Confirm the `mobiles` format: is `91XXXXXXXXXX` required, or is a bare 10-digit number accepted?
- [ ] Confirm whether `sender` in the body is ignored unless the Flow uses "FromAPI".
- [ ] Confirm the flag types: are `short_url` and `realTimeResponse` strings `"0"`/`"1"`, or numbers?
- [ ] Confirm what a `realTimeResponse: "1"` response contains (delivery status inline?).
- [ ] Read `combineProviderOverrides` → `resolveOverrideLayers` on `next` once more. Confirm that a step-level provider override set in the dashboard arrives in `bridgeProviderData` as `{ templateId, variables }` (not nested under `_passthrough`).
- [ ] Confirm the `keyCaseObject` semantics (does a mapped key skip snake-casing?).
- [ ] Run `pnpm --filter @novu/providers test -- msg91` **[VERIFY filter name]**, then `pnpm run test:providers`, then `pnpm lint`.
- [ ] Rebase onto the latest `next` immediately before opening the PR (Ruach's branch needed two merges from `next`).
