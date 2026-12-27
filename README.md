# Serqo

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

Serqo is a search results API that returns structured Google and Bing results for web, image, news and video searches from one endpoint. It also offers Google autocomplete with multi-step keyword expansion, Google Trends trending topics, and an account endpoint that reports plan, credits and limits. Requests use an x-api-key header, and failed requests are not charged. Serqo publishes its own OpenAPI 3.1 contract, official SDKs for six languages and a local MCP server. Accounts start with one-time free credits; paid monthly plans and one-time credit packs are self-serve.

**Areas:** Search · SERP · Google · Bing · Autocomplete · Trends · SEO · AI Agents

## Serqo on APIs.io

Everything profiled for Serqo is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/serqo/](https://apis.io/providers/serqo/)** — or go straight to one of the APIs or properties below.

### APIs (3)

- [Serqo Account API](https://apis.io/apis/serqo/serqo-account-api/) — API key account information
- [Serqo Health API](https://apis.io/apis/serqo/serqo-health-api/) — Service health checks
- [Serqo Search API](https://apis.io/apis/serqo/serqo-search-api/) — Search requests and supported engines

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Serqo Agentic Access](https://apis.io/agentic-access/serqo/serqo-agentic-access/)

#### JSON Schema (7)

The data models the API reads and writes.

- [AutocompleteRequest](https://apis.io/schemas/serqo/serqo-autocomplete-request/)
- [MeSuccess](https://apis.io/schemas/serqo/serqo-me-success/)
- [PostV1SearchRequest](https://apis.io/schemas/serqo/serqo-post-v1-search-request/)
- [PostV1SearchResponse](https://apis.io/schemas/serqo/serqo-post-v1-search-response/)
- [SearchRequest](https://apis.io/schemas/serqo/serqo-search-request/)
- [SearchSuccess](https://apis.io/schemas/serqo/serqo-search-success/)
- [TrendsRequest](https://apis.io/schemas/serqo/serqo-trends-request/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Serqo Context](https://apis.io/jsonld/serqo/serqo-context/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Serqo Openapi Overlay](https://apis.io/overlays/serqo/serqo-openapi-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Serqo API Rules](https://apis.io/rules/serqo/serqo-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Serqo Authentication](https://apis.io/security/serqo/serqo-authentication/)
- [Serqo Domain Security](https://apis.io/security/serqo/serqo-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Serqo Plans Pricing](https://apis.io/plans/serqo/serqo-plans-pricing/)

#### Rate limits (2)

Published request limits.

- [Serqo Account Rate Limits](https://apis.io/rate-limits/serqo/serqo-account-rate-limits/)
- [Serqo Rate Limits](https://apis.io/rate-limits/serqo/serqo-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://serqo.io/)
- [Documentation](https://serqo.io/docs)
- [Getting started](https://serqo.io/docs/quickstart)
- [API reference](https://serqo.io/docs/reference)
- [Pricing](https://serqo.io/pricing)
- [Sign up](https://serqo.io/signin?mode=signup&next=%2Fconsole%2Fplayground)
- [Support](https://serqo.io/contact)
- [Terms of service](https://serqo.io/terms)
- [Privacy policy](https://serqo.io/privacy)
- [GitHub](https://github.com/serqo-io)
- [Status](https://serqo.io/status)

## API Evangelist rating

**Kin Score 37.1** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 64.3 |
| Contract quality | 23.9 |
| Contract governance | 22.0 |
| Operational transparency | 4.8 |
| Developer ergonomics | 42.9 |
| Access clarity | 61.7 |

**Agent readiness 16.9** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 18.6** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/serqo/](https://apis.io/providers/serqo/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Serqo: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/serqo/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
