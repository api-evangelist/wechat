# WeChat

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

WeChat (Weixin) is Tencent's flagship super-app, combining messaging, social, payments, mini-apps, official-account publishing, video, enterprise collaboration, and cloud hosting under a single identity. Its developer surface spans the WeChat Open Platform (third-party app login and authorization), Mini Programs (client and server APIs), Mini Games, Official Accounts and Service Accounts, WeChat Pay (APIv3 for mainland China and Global v3 for cross-border merchants), WeChat Work / WeCom (Enterprise WeChat), WeChat Channels (Video Accounts), WeChat Shop, and WeChat Cloud Hosting — addressing over a billion monthly active users primarily in China and across the WeChat international footprint.

**Areas:** Messaging · Social · Payments · Mini Programs · Mini Games · Official Accounts · Enterprise Communication · Cloud Hosting · Video · Identity · China · Super App

## WeChat on APIs.io

Everything profiled for WeChat is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/wechat/](https://apis.io/providers/wechat/)** — or go straight to one of the APIs or properties below.

### APIs (16)

- [WeChat Mini Programs Server API](https://apis.io/apis/wechat/wechat-mini-programs-server-api/) — Backend HTTPS/JSON APIs that Mini Program operators call from their own servers to authenticate user sessions (code2Session), mint access tokens, send…
- [WeChat Mini Programs Client API](https://apis.io/apis/wechat/wechat-mini-programs-client-api/) — Client-side JavaScript API exposed inside the WeChat runtime to Mini Programs and Mini Games. Covers network (wx.request, wx.downloadFile, wx.uploadFile),…
- [WeChat Pay APIv3 (Direct-Connect Merchant)](https://apis.io/apis/wechat/wechat-pay-apiv3-direct-merchant/) — WeChat Pay's third-generation REST API for mainland-China direct-connect merchants. Authenticates with merchant API certificates and platform-key signed…
- [WeChat Pay APIv3 (Service Provider / Partner)](https://apis.io/apis/wechat/wechat-pay-apiv3-service-provider/) — WeChat Pay's APIv3 in "service provider" mode, used by payment platforms and ISVs to onboard and operate sub-merchants. Adds combined-order JSAPI/Native/App…
- [WeChat Pay Global v3 API](https://apis.io/apis/wechat/wechat-pay-global-v3/) — Cross-border WeChat Pay surface for international institutions and merchants accepting payments from WeChat users outside mainland China. Provides a…
- [WeChat Open Platform — Mobile App Login (OAuth 2.0)](https://apis.io/apis/wechat/wechat-open-platform-mobile-login/) — OAuth 2.0 authorization flow exposed by the WeChat Open Platform for native iOS, Android, and HarmonyOS apps. Apps redirect into WeChat to obtain an…
- [WeChat Open Platform — Website Login (QR OAuth)](https://apis.io/apis/wechat/wechat-open-platform-website-login/) — Web-based OAuth 2.0 login that renders a WeChat QR code on third-party websites. End users scan the code in WeChat to authenticate; the website receives a…
- [WeChat Open Platform — Third-Party Platform API](https://apis.io/apis/wechat/wechat-open-platform-third-party/) — API surface that lets authorized ISVs operate Official Accounts and Mini Programs on behalf of merchant clients ("代商家调用接口"). Covers merchant authorization…
- [WeChat Official Accounts API](https://apis.io/apis/wechat/wechat-official-accounts-api/) — HTTPS/JSON APIs for WeChat Official Accounts (Subscription Accounts and Service Accounts) — the publishing surface used by media, brands, and businesses to…
- [WeChat Work (WeCom) API](https://apis.io/apis/wechat/wechat-work-api/) — Server API for Enterprise WeChat / WeCom — Tencent's enterprise collaboration suite. All calls are HTTPS/JSON, UTF-8 encoded, and require an access token.…
- [WeChat Cloud Hosting API](https://apis.io/apis/wechat/wechat-cloud-hosting-api/) — WeChat Cloud Hosting (微信云托管) is Tencent's cloud-native, ops-free container deployment service tightly integrated into the WeChat ecosystem. Documented as "a…
- [WeChat Channels (Video Accounts) Developer Surface](https://apis.io/apis/wechat/wechat-channels-api/) — WeChat Channels (视频号) is WeChat's short-video and livestreaming product. The developer surface — exposed through the Mini Programs platform and Channels…
- [WeChat Shop (微信小店) API](https://apis.io/apis/wechat/wechat-shop-api/) — WeChat Shop (微信小店) is WeChat's unified merchant storefront tying together Mini Programs, Channels livestreaming, Official Accounts, and WeChat Search. APIs…
- [WeChat Access Token API](https://apis.io/apis/wechat/wechat-access-token-api/) — Application-level access token management.
- [WeChat Login API](https://apis.io/apis/wechat/wechat-login-api/) — Mini Program login and session exchange.
- [WeChat User Information API](https://apis.io/apis/wechat/wechat-user-information-api/) — User identity (UnionID) lookups.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (2)

Event-driven and webhook contracts.

- [Wechat Webhooks](https://apis.io/asyncapis/wechat/wechat-webhooks/)
- [WeChat Webhooks (Official Accounts, WeChat Pay APIv3, WeCom)](https://apis.io/asyncapis/wechat/wechat-webhooks-asyncapi/)

#### Event channels (20)

Individual events and webhooks the provider emits.

- [officialaccount/event/location](https://apis.io/channels/wechat/officialaccount-event-location/)
- [officialaccount/event/menu/click](https://apis.io/channels/wechat/officialaccount-event-menu-click/)
- [officialaccount/event/menu/view](https://apis.io/channels/wechat/officialaccount-event-menu-view/)
- [officialaccount/event/scan](https://apis.io/channels/wechat/officialaccount-event-scan/)
- [officialaccount/event/subscribe](https://apis.io/channels/wechat/officialaccount-event-subscribe/)
- [officialaccount/event/templatemessage/finish](https://apis.io/channels/wechat/officialaccount-event-templatemessage-finish/)
- [officialaccount/event/unsubscribe](https://apis.io/channels/wechat/officialaccount-event-unsubscribe/)
- [officialaccount/message/image](https://apis.io/channels/wechat/officialaccount-message-image/)
- [officialaccount/message/link](https://apis.io/channels/wechat/officialaccount-message-link/)
- [officialaccount/message/location](https://apis.io/channels/wechat/officialaccount-message-location/)
- [officialaccount/message/shortvideo](https://apis.io/channels/wechat/officialaccount-message-shortvideo/)
- [officialaccount/message/text](https://apis.io/channels/wechat/officialaccount-message-text/)
- [officialaccount/message/video](https://apis.io/channels/wechat/officialaccount-message-video/)
- [officialaccount/message/voice](https://apis.io/channels/wechat/officialaccount-message-voice/)
- [wechatpay/refund/success](https://apis.io/channels/wechat/wechatpay-refund-success/)
- [wechatpay/transaction/success](https://apis.io/channels/wechat/wechatpay-transaction-success/)
- [wecom/event/menu/click](https://apis.io/channels/wechat/wecom-event-menu-click/)
- [wecom/event/subscribe](https://apis.io/channels/wechat/wecom-event-subscribe/)
- [wecom/event/unsubscribe](https://apis.io/channels/wechat/wecom-event-unsubscribe/)
- [wecom/message/text](https://apis.io/channels/wechat/wecom-message-text/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [WeChat Agentic Access](https://apis.io/agentic-access/wechat/wechat-agentic-access/)

#### JSON Schema (1)

The data models the API reads and writes.

- [WeChatError](https://apis.io/schemas/wechat/wechat-we-chat-error/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Wechat Context](https://apis.io/jsonld/wechat/wechat-context/)

#### Collections (4)

Postman and Open Collection request collections.

- [WeChat Mini Program Server API (subset)](https://apis.io/collections/wechat/open-wechat/)
- [WeChat Mini Program Server API (subset) Access Token API](https://apis.io/collections/wechat/open-wechat-access-token-api/)
- [WeChat Mini Program Server API (subset) Access Token Login API](https://apis.io/collections/wechat/open-wechat-login-api/)
- [WeChat Mini Program Server API (subset) Access Token User Information API](https://apis.io/collections/wechat/open-wechat-user-information-api/)

#### Overlays (3)

OpenAPI overlays, including conversational phrasing for each operation.

- [WeChat Access Token Api Phrasing Overlay](https://apis.io/overlays/wechat/wechat-access-token-api-phrasing-overlay/)
- [WeChat Login Api Phrasing Overlay](https://apis.io/overlays/wechat/wechat-login-api-phrasing-overlay/)
- [WeChat User Information Api Phrasing Overlay](https://apis.io/overlays/wechat/wechat-user-information-api-phrasing-overlay/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [WeChat — asyncapi rules](https://apis.io/rules/wechat/wechat-asyncapi-spectral-rules/)
- [WeChat API Rules](https://apis.io/rules/wechat/wechat-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [WeChat Authentication](https://apis.io/security/wechat/wechat-authentication/)
- [WeChat Domain Security](https://apis.io/security/wechat/wechat-domain-security/)

#### Rate limits (1)

Published request limits.

- [WeChat Rate Limits](https://apis.io/rate-limits/wechat/wechat-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.wechat.com/)
- [Documentation](https://developers.weixin.qq.com/doc/)
- [Getting started](https://developers.weixin.qq.com/miniprogram/en/dev/framework/quickstart/)
- [API reference](https://developers.weixin.qq.com/miniprogram/en/dev/)
- [Support](https://developers.weixin.qq.com/community/develop/doc)
- [Terms of service](https://www.weixin.qq.com/agreement?lang=en_US)
- [Privacy policy](https://www.tencent.com/en-us/privacy-policy.html)
- [GitHub](https://github.com/wechat-miniprogram)

## API Evangelist rating

**Kin Score 45.5** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 57.1 |
| Contract quality | 58.1 |
| Contract governance | 13.6 |
| Operational transparency | 4.8 |
| Developer ergonomics | 85.7 |
| Access clarity | 34.8 |

**Agent readiness 23.6** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | na |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | na |
| Error Semantics | — |
| OpenAPI Examples | partial |
| Rate Limit Signal | — |
| Event Surface Described | verified |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | na |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 12.5** — Payments

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/wechat/](https://apis.io/providers/wechat/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for WeChat: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/wechat/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
