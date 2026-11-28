# wedAPI — P2P AI API Marketplace

**One marketplace connecting independent AI API providers with developers and businesses.**

wedAPI is being developed as a peer-to-peer (P2P) AI API marketplace. Providers onboard their own upstream capacity and submit model offers; customers discover approved offers and use wedAPI-issued API keys; wedAPI provides the marketplace control plane for provider review, routing, metering, and financial records.

> **Product model:** Customers use wedAPI accounts and wedAPI API keys. Providers own and connect their upstream credentials. Consumer BYOK is not the target marketplace model.

[All organization repositories](https://github.com/orgs/wedAPI/repositories) · [Main website repository](https://github.com/wedAPI/wedAPI)

---

## 1. Product and participants

| Participant | Responsibilities |
| --- | --- |
| **Customer / Developer** | Discover approved model offers, create a wedAPI account and API key, integrate applications, and view account, usage, and wallet information as those capabilities become available. |
| **Provider / Seller** | Apply to join, provide business details, connect provider-owned upstream credentials, submit model mappings and commercial offers, and manage offer availability. |
| **wedAPI Operations / Admin** | Review providers, models, and offers; manage trust and safety; investigate exceptions; and oversee routing, usage, wallet, and payout workflows. |

### Target marketplace request lifecycle

This is the intended end-to-end design. It is **not** a claim that live inference or real-money settlement is currently enabled.

```mermaid
flowchart LR
    C[Customer application] --> FE[wedAPI Frontend]
    P[Provider] --> FE
    A[Operations / Admin] --> FE
    FE --> API[Backend API]
    API --> AUTH[Account and API-key auth]
    API --> CAT[Approved model and offer catalog]
    API --> GW[Marketplace gateway]
    GW --> POLICY[Offer selection and policy]
    POLICY --> AD[Approved provider adapter]
    AD --> UP[Provider upstream API]
    API --> DB[(PostgreSQL)]
    GW --> METER[Usage and billing controls]
    METER --> LEDGER[Wallet and settlement ledger]
    LEDGER --> DB
    A --> REVIEW[Provider / model / offer review]
    REVIEW --> API
```

Expected request controls include wedAPI key authentication, approved-offer resolution, account and spend checks, provider credential retrieval on the server, provider routing, trusted usage validation, and idempotent financial recording. The inference path must fail closed until all required controls are integrated and tested.

---

## 2. Repository directory

| Repository | Responsibility | Observed state |
| --- | --- | --- |
| [wedAPI](https://github.com/wedAPI/wedAPI) | Public website, product positioning, catalog preview, and shared product/architecture documentation. | Static HTML/CSS/JavaScript preview. The P2P product direction is documented on feature branches; the default branch README still describes the preview-only baseline. |
| [wedAPI-Frontend](https://github.com/wedAPI/wedAPI-Frontend) | Customer, provider, and admin web workspace. | Static HTML/CSS/JavaScript MVP on `feat/frontend-mvp` and `feat/p2p-marketplace`; those branches expose different workflows and backend contracts. |
| [wedAPI-Backend](https://github.com/wedAPI/wedAPI-Backend) | Identity, API keys, provider onboarding, catalog, provider adapters, gateway, usage, wallet, and admin APIs. | Node.js, TypeScript, Fastify, PostgreSQL, SQL migrations, and Vitest foundations on feature branches. Gateway/payment activation remains gated. |
| [wedAPI-Infra](https://github.com/wedAPI/wedAPI-Infra) | PostgreSQL, local orchestration, container definitions, reverse proxy, CI validation, and deployment guidance. | Docker Compose/container scaffolding and documentation on feature branches. CI is validation-only; no production deployment is asserted. |
| [.github](https://github.com/wedAPI/.github) | Organization profile and shared GitHub community information. | This file is the proposed organization overview. It is being reviewed on a feature branch and is not yet on `main`. |

---

## 3. Implementation status — verified against repository branches

The following is a conservative summary of repository contents and README/architecture declarations reviewed for this update. A feature branch is not a release, and code presence is not proof of production operation.

| Capability | Status | Evidence / limitation |
| --- | --- | --- |
| Public storefront and model catalog preview | **Available as preview** | The main website repository contains static pages and illustrative catalog data. Sample entries/prices are not live offers. |
| Customer/provider/admin frontend | **MVP in progress** | Feature branches contain registration/login, API-key management, provider workflows, marketplace catalog, and moderation UI. |
| Account and wedAPI API-key foundation | **Implemented in backend feature branches** | Auth and API-key routes are present; raw customer keys are intended to be shown once and stored as hashes. |
| Provider onboarding and moderation | **Foundation implemented** | Provider profiles, model/offer submissions, review actions, and audit records exist in backend feature branches. Manual approval remains required. |
| Provider credential protection | **Foundation implemented** | Provider-owned upstream credentials are encrypted server-side; secrets must not be exposed to customers or frontend assets. |
| Provider adapters and health checks | **Partial / branch-dependent** | Adapter framework and provider health/routing code exist on different branches. Provider registration and commercial authorization remain gated. |
| Marketplace inference | **Not live / disabled** | On `feat/backend-mvp`, `POST /v1/chat/completions` stops with `503 BILLING_NOT_READY`; no upstream request is sent and no wallet is charged. The separate `feat/p2p-marketplace` branch documents routing behind `MARKETPLACE_ROUTING_ENABLED=false`. |
| Wallet ledger and settlement primitives | **Backend foundation** | Wallet transactions, reservations, settlement primitives, provider earning/payout-request records, and recovery states are documented in `feat/backend-mvp`; these are not evidence of a complete live billing operation. |
| Top-up intent and SePay webhook | **Integration foundation / test-gated** | Migration and route code exist on `feat/backend-mvp`. The README requires configuration and end-to-end reconciliation tests, says to start in SePay Test mode, and calls for production HMAC-SHA256 support before a public live-money launch. |
| Provider payouts | **Request state only / manual transfer** | Provider payout requests reserve funds; actual transfers are described as manual/off-platform. |
| Production hosting and operations | **Not verified** | Infra branches provide local Compose, containers, reverse-proxy and CI validation scaffolding. No production deployment is claimed. |

### Backend feature-branch distinction

The two principal backend branches are **diverged**, not interchangeable:

- `feat/backend-mvp` is 136 commits ahead of `main` and contains migrations through `007_sepay_bank_transfer.sql`, wallet reservation/settlement and request-recovery foundations, top-up intents, and SePay webhook code. Its chat-completions route deliberately returns `BILLING_NOT_READY` before any upstream call.
- `feat/p2p-marketplace` is 123 commits ahead of `main` and contains a different P2P implementation path, including provider health/routing and multi-offer selection code. Its own README requires `MARKETPLACE_ROUTING_ENABLED=false` until billing and settlement safety are complete.
- Comparing `feat/p2p-marketplace` to `feat/backend-mvp` reports a divergence of 103 commits ahead and 90 behind. Do not combine migrations or deploy either branch as though they were a single integrated release.

### Frontend / backend / infra branch alignment

| Workstream | Branch documented by its README | Backend contract |
| --- | --- | --- |
| Frontend MVP | `wedAPI-Frontend:feat/frontend-mvp` | `wedAPI-Backend:feat/backend-mvp` |
| Frontend P2P console | `wedAPI-Frontend:feat/p2p-marketplace` | `wedAPI-Backend:feat/p2p-marketplace` |
| Infra bootstrap | `wedAPI-Infra:chore/infra-bootstrap` | Backend Docker build targets `feat/backend-mvp` |
| Infra P2P stack | `wedAPI-Infra:feat/p2p-marketplace` | Backend Docker build targets `feat/p2p-marketplace` |
| Infra documentation-only update | `wedAPI-Infra:feat/p2p-marketplace-infra` | Documentation branch; not a deployed stack |

These branch contracts should be reconciled before choosing a canonical integration branch. The existence of multiple working tracks is a coordination issue, not proof of a working end-to-end release.

---

## 4. Architecture and technology

- **Website and frontend:** static HTML, CSS, and JavaScript; no frontend package build step is declared for the reviewed MVP branches.
- **Backend:** Node.js 20+, TypeScript, Fastify 5, PostgreSQL, SQL migrations, and Vitest (see backend `package.json` and README on `feat/backend-mvp`).
- **Infrastructure:** Docker Compose, PostgreSQL, backend/frontend container definitions, Nginx reverse proxy, environment templates, and GitHub Actions validation on the reviewed infra feature branches.
- **Security boundaries:** customer API keys are hashed; provider upstream credentials are encrypted and server-side; provider destinations must be trusted/allowlisted; pricing, usage, and wallet calculations must be server-authoritative.

### Key backend domains

1. Identity, sessions, and customer API keys.
2. Provider profiles, memberships, and encrypted credentials.
3. Canonical models, provider-specific model IDs, and verified offers.
4. Provider adapters, health checks, and routing policy.
5. Usage events, pricing snapshots, and request recovery.
6. Consumer wallet, provider payable ledger, and payout requests.
7. Admin review, moderation audit, and operational controls.

---

## 5. Roadmap and release gates

1. **Branch and contract convergence** — select canonical Frontend, Backend, and Infra branches; reconcile API contracts and migration history before integration.
2. **Marketplace foundation** — complete provider onboarding, model mapping, offer submission, manual review, and verified public catalog.
3. **Provider integration** — obtain written authorization, official API documentation, test credentials, and confirmed pricing; implement and test a specific provider adapter.
4. **Safe gateway** — complete provider routing, maximum-cost estimation, wallet reservation, trusted usage validation, timeout recovery, idempotency, and atomic settlement before enabling customer inference.
5. **Wallet and payments** — complete SePay configuration, test-mode and webhook verification, reconciliation, refunds, accounting/legal review, and explicit live-money approval. Complete actual payout operations separately.
6. **Production readiness** — security review, TLS/CORS, rate limits, observability, backups and restore tests, incident response, deployment approvals, and operational support.

A capability may be labelled **Live** only after code, integration tests, configuration, commercial permission, monitoring, and release approval are all verified.

---

## 6. Provider trust and commercial safeguards

- **ViLao is a candidate for provider evaluation only.** No partnership, reseller authorization, integration activation, or commercial relationship is claimed here.
- Obtain written permission for resale/distribution and end-customer traffic before publishing or routing a provider-backed offer.
- Verify provider terms, model IDs, endpoint documentation, billing units, wholesale rates, customer retail rates, rate limits, data handling, uptime, support, and refund rules.
- Keep all upstream credentials in encrypted backend storage or a managed secret system. Never commit credentials or place them in browser code.
- Only approved providers, active models, and verified active offers may appear as available.
- Do not publish guessed prices, uptime, ratings, provider verification, or request counts.
- Do not enable customer deposits, billable inference, withdrawable provider earnings, or live payouts based only on the existence of database tables or API routes.

---

## 7. Developer workflow

1. Read the target repository README and branch-specific architecture document.
2. Confirm which Frontend/Backend/Infra branch contract you are using.
3. Create a focused feature branch; do not commit directly to `main`.
4. Keep migrations, API contracts, environment variables, and documentation synchronized.
5. Run the repository's documented typecheck, tests, migrations, and local integration checks.
6. Open a pull request with scope, branch compatibility, test evidence, security considerations, and rollback notes.
7. Wait for explicit approval before merging or deploying.

Example:

```bash
git clone https://github.com/wedAPI/wedAPI-Backend.git
cd wedAPI-Backend
git switch -c feat/your-change
npm install
npm run typecheck
npm test
```

Use the exact scripts and setup instructions in the selected branch's README. Do not assume every branch or repository has identical scripts.

---

## 8. Source documentation

### Product and website
- [Main website README](https://github.com/wedAPI/wedAPI/blob/main/README.md)
- [P2P website README](https://github.com/wedAPI/wedAPI/blob/feat/p2p-marketplace/README.md)
- [Product plan](https://github.com/wedAPI/wedAPI/blob/main/docs/PRODUCT_PLAN.md)
- [Technical architecture](https://github.com/wedAPI/wedAPI/blob/main/docs/TECHNICAL_ARCHITECTURE.md)
- [Provider onboarding](https://github.com/wedAPI/wedAPI/blob/main/docs/PROVIDER_ONBOARDING.md)

### Frontend
- [Frontend MVP README](https://github.com/wedAPI/wedAPI-Frontend/blob/feat/frontend-mvp/README.md)
- [P2P frontend README](https://github.com/wedAPI/wedAPI-Frontend/blob/feat/p2p-marketplace/README.md)
- [P2P frontend architecture](https://github.com/wedAPI/wedAPI-Frontend/blob/feat/p2p-marketplace/docs/architecture/p2p-marketplace.md)

### Backend
- [Backend MVP README](https://github.com/wedAPI/wedAPI-Backend/blob/feat/backend-mvp/README.md)
- [Backend P2P README](https://github.com/wedAPI/wedAPI-Backend/blob/feat/p2p-marketplace/README.md)
- [Backend P2P architecture](https://github.com/wedAPI/wedAPI-Backend/blob/feat/backend-mvp/docs/P2P_MARKETPLACE_ARCHITECTURE.md)

### Infrastructure
- [Infra bootstrap README](https://github.com/wedAPI/wedAPI-Infra/blob/chore/infra-bootstrap/README.md)
- [P2P infrastructure README](https://github.com/wedAPI/wedAPI-Infra/blob/feat/p2p-marketplace/README.md)
- [Deployment guide](https://github.com/wedAPI/wedAPI-Infra/blob/feat/p2p-marketplace/docs/deployment.md)

---

## 9. Governance and update policy

- This organization page summarizes repository evidence; repository code, tests, branch-specific READMEs, and approved release notes remain the source of truth.
- Keep feature branches and pull requests as the normal change path.
- No merge to `main`, production deployment, provider activation, or real-money operation is authorized by this document.
- Update this page when a verified capability or canonical branch changes. Record uncertainty instead of turning assumptions into claims.
- Review this page after cross-repository API, schema, architecture, or release changes.

**wedAPI is under active development.** This overview is a reviewable snapshot, not a production-readiness certification.
