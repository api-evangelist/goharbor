# GoHarbor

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

Harbor is an open source, CNCF-hosted registry that stores, signs and scans OCI artifacts, adding the policy and identity layer a plain container registry lacks: projects, RBAC and robot accounts, vulnerability scanning and SBOM generation, Cosign content trust, tag retention and immutability, quotas, replication between registries and P2P preheat. It is Apache-2.0 and self-hosted, so every API base URL is the operator's own deployment rather than a vendor endpoint. Harbor publishes a 203-operation v2.0 REST API in its own repository, serves a live Swagger UI from every instance at /devcenter-api-2.0, speaks the OCI Distribution Specification on /v2/, emits ten project event types over webhooks in CloudEvents 1.0 format, and ships an official CLI, Go client, Helm chart and Terraform provider.

**Areas:** Container Registry · Containers · Artifacts · Vulnerability Scanning · Supply Chain Security · OCI · Open Source · Kubernetes · DevOps · Replication

## GoHarbor on APIs.io

Everything profiled for GoHarbor is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/goharbor/](https://apis.io/providers/goharbor/)** — or go straight to one of the APIs or properties below.

### APIs (38)

- [GoHarbor Health API](https://apis.io/apis/goharbor/goharbor-health-api/) — The health API from GoHarbor — 2 operation(s) for health.
- [GoHarbor Replication API](https://apis.io/apis/goharbor/goharbor-replication-api/) — The replication API from GoHarbor — 2 operation(s) for replication.
- [GoHarbor Scan API](https://apis.io/apis/goharbor/goharbor-scan-api/) — The scan API from GoHarbor — 1 operation(s) for scan.
- [GoHarbor Search API](https://apis.io/apis/goharbor/goharbor-search-api/) — The search API from GoHarbor — 1 operation(s) for search.
- [GoHarbor Artifact API](https://apis.io/apis/goharbor/goharbor-artifact-api/) — The artifact API from GoHarbor — 9 operation(s) for artifact.
- [GoHarbor Configure API](https://apis.io/apis/goharbor/goharbor-configure-api/) — The configure API from GoHarbor — 2 operation(s) for configure.
- [GoHarbor Gc API](https://apis.io/apis/goharbor/goharbor-gc-api/) — The gc API from GoHarbor — 4 operation(s) for gc.
- [GoHarbor Icon API](https://apis.io/apis/goharbor/goharbor-icon-api/) — The icon API from GoHarbor — 1 operation(s) for icon.
- [GoHarbor Immutable API](https://apis.io/apis/goharbor/goharbor-immutable-api/) — The immutable API from GoHarbor — 2 operation(s) for immutable.
- [GoHarbor Label API](https://apis.io/apis/goharbor/goharbor-label-api/) — The label API from GoHarbor — 2 operation(s) for label.
- [GoHarbor Ldap API](https://apis.io/apis/goharbor/goharbor-ldap-api/) — The Ldap API from GoHarbor — 4 operation(s) for ldap.
- [GoHarbor Member API](https://apis.io/apis/goharbor/goharbor-member-api/) — The member API from GoHarbor — 2 operation(s) for member.
- [GoHarbor Oidc API](https://apis.io/apis/goharbor/goharbor-oidc-api/) — The oidc API from GoHarbor — 1 operation(s) for oidc.
- [GoHarbor Permissions API](https://apis.io/apis/goharbor/goharbor-permissions-api/) — The permissions API from GoHarbor — 1 operation(s) for permissions.
- [GoHarbor Ping API](https://apis.io/apis/goharbor/goharbor-ping-api/) — The ping API from GoHarbor — 1 operation(s) for ping.
- [GoHarbor Preheat API](https://apis.io/apis/goharbor/goharbor-preheat-api/) — The preheat API from GoHarbor — 11 operation(s) for preheat.
- [GoHarbor Project API](https://apis.io/apis/goharbor/goharbor-project-api/) — The project API from GoHarbor — 9 operation(s) for project.
- [GoHarbor Project Metadata API](https://apis.io/apis/goharbor/goharbor-projectmetadata-api/) — The projectMetadata API from GoHarbor — 2 operation(s) for projectmetadata.
- [GoHarbor Purge API](https://apis.io/apis/goharbor/goharbor-purge-api/) — The purge API from GoHarbor — 4 operation(s) for purge.
- [GoHarbor Quota API](https://apis.io/apis/goharbor/goharbor-quota-api/) — The quota API from GoHarbor — 2 operation(s) for quota.
- [GoHarbor Registry API](https://apis.io/apis/goharbor/goharbor-registry-api/) — The registry API from GoHarbor — 6 operation(s) for registry.
- [GoHarbor Repository API](https://apis.io/apis/goharbor/goharbor-repository-api/) — The repository API from GoHarbor — 3 operation(s) for repository.
- [GoHarbor Retention API](https://apis.io/apis/goharbor/goharbor-retention-api/) — The Retention API from GoHarbor — 7 operation(s) for retention.
- [GoHarbor Robot API](https://apis.io/apis/goharbor/goharbor-robot-api/) — The robot API from GoHarbor — 2 operation(s) for robot.
- [GoHarbor scan data export API](https://apis.io/apis/goharbor/goharbor-scan-data-export-api/) — The scan data export API from GoHarbor — 4 operation(s) for scan data export.
- [GoHarbor Scan All API](https://apis.io/apis/goharbor/goharbor-scanall-api/) — The scanAll API from GoHarbor — 4 operation(s) for scanall.
- [GoHarbor Scanner API](https://apis.io/apis/goharbor/goharbor-scanner-api/) — The scanner API from GoHarbor — 7 operation(s) for scanner.
- [GoHarbor Schedule API](https://apis.io/apis/goharbor/goharbor-schedule-api/) — The schedule API from GoHarbor — 2 operation(s) for schedule.
- [GoHarbor Securityhub API](https://apis.io/apis/goharbor/goharbor-securityhub-api/) — The securityhub API from GoHarbor — 2 operation(s) for securityhub.
- [GoHarbor Statistic API](https://apis.io/apis/goharbor/goharbor-statistic-api/) — The statistic API from GoHarbor — 1 operation(s) for statistic.
- [GoHarbor System CVE Allowlist API](https://apis.io/apis/goharbor/goharbor-systemcveallowlist-api/) — The SystemCVEAllowlist API from GoHarbor — 1 operation(s) for systemcveallowlist.
- [GoHarbor User API](https://apis.io/apis/goharbor/goharbor-user-api/) — The user API from GoHarbor — 8 operation(s) for user.
- [GoHarbor Webhook API](https://apis.io/apis/goharbor/goharbor-webhook-api/) — The webhook API from GoHarbor — 7 operation(s) for webhook.
- [GoHarbor Webhookjob API](https://apis.io/apis/goharbor/goharbor-webhookjob-api/) — The webhookjob API from GoHarbor — 1 operation(s) for webhookjob.
- [GoHarbor Audit Log API](https://apis.io/apis/goharbor/goharbor-audit-log-api/) — The Audit Log API from GoHarbor — 3 operation(s) for audit log.
- [GoHarbor Job Service API](https://apis.io/apis/goharbor/goharbor-job-service-api/) — The Job Service API from GoHarbor — 6 operation(s) for job service.
- [GoHarbor System Info API](https://apis.io/apis/goharbor/goharbor-system-info-api/) — The System Info API from GoHarbor — 3 operation(s) for system info.
- [GoHarbor User Group API](https://apis.io/apis/goharbor/goharbor-user-group-api/) — The User Group API from GoHarbor — 3 operation(s) for user group.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Goharbor Webhooks](https://apis.io/asyncapis/goharbor/goharbor-webhooks/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [goharbor-mcp.yml](https://apis.io/servers/goharbor/goharbor-mcp-yml/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Goharbor Agentic Access](https://apis.io/agentic-access/goharbor/goharbor-agentic-access/)

#### Collections (15)

Postman and Open Collection request collections.

- [Harbor API](https://apis.io/collections/goharbor/open-goharbor/)
- [Harbor artifacts API](https://apis.io/collections/goharbor/open-goharbor-artifacts-api/)
- [Harbor artifacts audit API](https://apis.io/collections/goharbor/open-goharbor-audit-api/)
- [Harbor artifacts health API](https://apis.io/collections/goharbor/open-goharbor-health-api/)
- [Harbor artifacts projects API](https://apis.io/collections/goharbor/open-goharbor-projects-api/)
- [Harbor artifacts quotas API](https://apis.io/collections/goharbor/open-goharbor-quotas-api/)
- [Harbor artifacts registries API](https://apis.io/collections/goharbor/open-goharbor-registries-api/)
- [Harbor artifacts replication API](https://apis.io/collections/goharbor/open-goharbor-replication-api/)
- [Harbor artifacts repositories API](https://apis.io/collections/goharbor/open-goharbor-repositories-api/)
- [Harbor artifacts robots API](https://apis.io/collections/goharbor/open-goharbor-robots-api/)
- [Harbor artifacts scan API](https://apis.io/collections/goharbor/open-goharbor-scan-api/)
- [Harbor artifacts search API](https://apis.io/collections/goharbor/open-goharbor-search-api/)
- [Harbor artifacts tags API](https://apis.io/collections/goharbor/open-goharbor-tags-api/)
- [Harbor artifacts usergroups API](https://apis.io/collections/goharbor/open-goharbor-usergroups-api/)
- [Harbor artifacts webhooks API](https://apis.io/collections/goharbor/open-goharbor-webhooks-api/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Goharbor Harbor Api Overlay](https://apis.io/overlays/goharbor/goharbor-harbor-api-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [GoHarbor — harbor rules](https://apis.io/rules/goharbor/goharbor-harbor-spectral-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Goharbor Authentication](https://apis.io/security/goharbor/goharbor-authentication/)
- [Goharbor Domain Security](https://apis.io/security/goharbor/goharbor-domain-security/)
- [Goharbor Vulnerability Disclosure](https://apis.io/security/goharbor/goharbor-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Goharbor Scopes](https://apis.io/scopes/goharbor/goharbor-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Goharbor Plans Pricing](https://apis.io/plans/goharbor/goharbor-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Goharbor Rate Limits](https://apis.io/rate-limits/goharbor/goharbor-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Goharbor Finops](https://apis.io/finops/goharbor/goharbor-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://goharbor.io/)
- [Documentation](https://goharbor.io/docs/)
- [Getting started](https://goharbor.io/docs/2.15.0/install-config/)
- [API reference](https://goharbor.io/docs/2.15.0/working-with-projects/using-api-explorer/)
- [Support](https://goharbor.io/community/)
- [Blog](https://goharbor.io/blog/index.xml)
- [Terms of service](https://lfprojects.org/policies/terms-of-use/)
- [Privacy policy](https://lfprojects.org/policies/privacy-policy/)
- [GitHub](https://github.com/goharbor)
- [Status](https://status.goharbor.io)

## API Evangelist rating

**Kin Score 62.1** — strong · rubric 0.25.0 · scored 2026-10-23

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 55.6 |
| Contract governance | 63.6 |
| Operational transparency | 50.0 |
| Developer ergonomics | 70.8 |
| Access clarity | 28.9 |

**Agent readiness 39.6** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | partial |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | yes |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | yes |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |

**Regulatory alignment 45.1** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/goharbor/](https://apis.io/providers/goharbor/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for GoHarbor: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/goharbor/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
