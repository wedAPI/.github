# wedAPI — P2P AI API Marketplace

**A marketplace connecting AI API providers with developers through one unified platform.**

wedAPI is being built as a peer-to-peer (P2P) marketplace for AI APIs. Providers can apply to offer API models and services; customers can discover approved offers and access them through wedAPI; administrators review providers and offers and oversee platform operations.

> **Product principle:** wedAPI is a marketplace and managed API access layer. Customers use wedAPI accounts and API keys; providers supply and manage their own upstream credentials. Customer BYOK is not the target product model.

[Organization repositories](https://github.com/orgs/wedAPI/repositories) · [Main website repository](https://github.com/wedAPI/wedAPI)

---

## 1. How wedAPI works

wedAPI brings three groups together:

| Role | What they do |
| --- | --- |
| **Customer / Developer** | Explore marketplace offers, create a wedAPI account and API key, integrate applications, and view usage and wallet information as those capabilities become available. |
| **Provider** | Apply to join, submit provider details and upstream credentials, and publish models/offers for review. |
| **Admin** | Review provider applications and offers, manage marketplace trust and operations, and oversee routing, usage, and billing workflows as they are implemented. |

### Target request flow

The diagram describes the intended P2P architecture, not a claim that every component is already production-ready.

```mermaid
flowchart LR
    C[Customer / Developer] --> FE[wedAPI Frontend]
    P[Provider] --> FE
    A[Admin] --> FE
    FE --> API[Backend API]
    API --> AUTH[Identity & API Keys]
    API --> CAT[Approved Marketplace Catalog]
    API --> GW[Marketplace API Gateway]
    GW --> AD[Provider Adapters]
    AD --> UP[Upstream AI Providers]
    API --> DB[(Platform Database)]
    GW --> USG[Usage & Billing Ledger]
    USG --> DB
    A --> OPS[Review & Operations]
    OPS --> API
```

A marketplace request is intended to use a customer’s wedAPI key, resolve an approved offer and provider-side credentials, check pricing and wallet eligibility, route to the provider, record usage, and settle the charge. The complete end-to-end flow is still under development.

---

## 2. Repository map

| Repository | Responsibility | Current code / documentation |
| --- | --- | --- |
| [wedAPI](https://github.com/wedAPI/wedAPI) | Main public-facing website, product direction, and shared product documentation. | Static HTML/CSS/JavaScript preview and product/architecture/provider-onboarding docs. |
| [wedAPI-Frontend](https://github.com/wedAPI/wedAPI-Frontend) | Customer, provider, and admin-facing web application. | Static HTML/CSS/JavaScript MVP on `feat/p2p-marketplace`; backend integration and production hardening remain incomplete. |
| [wedAPI-Backend](https://github.com/wedAPI/wedAPI-Backend) | API, identity, API keys, provider onboarding, catalog, and marketplace services. | Node.js, TypeScript, Fastify, and PostgreSQL foundation. See the branch-specific notes below. |
| [wedAPI-Infra](https://github.com/wedAPI/wedAPI-Infra) | Local development, containers, validation workflows, and deployment documentation. | Infrastructure scaffolding and documentation; this is not evidence of a live production deployment. |
| [.github](https://github.com/wedAPI/.github) | Organization-wide profile and shared GitHub community information. | This organization overview is maintained in `profile/README.md`. |

### Working branches and implementation notes

Repository work is spread across feature branches; the existence of a branch does not mean its changes have been merged or released.

- **Main website:** `design/developer-platform-mixed` and `feat/p2p-marketplace` contain website/product work beyond the older `main` baseline.
- **Frontend:** `feat/p2p-marketplace` contains the P2P-oriented frontend MVP.
- **Backend:** `feat/backend-mvp` documents the newer P2P foundation, including accounts, API keys, provider onboarding, catalog, wallet/transaction foundations, and admin review routes. Its README explicitly states that `/v1/chat/completions` remains unavailable (501) until marketplace routing, credential resolution, verified pricing, wallet preflight, usage settlement, and atomic debit are implemented.
- **Backend transitional branch:** `feat/p2p-marketplace` documents an earlier transitional state, including a legacy consumer-supplied-key path. Treat that path as transitional, not as the target wedAPI product model.
- **Infrastructure:** `feat/p2p-marketplace`, `feat/p2p-marketplace-infra`, and `chore/infra-bootstrap` contain infrastructure work and documentation. Confirm the exact branch and workflow before relying on any deployment instructions.

For the authoritative implementation state, read the README and docs on the branch you intend to work with.

---

## 3. Product capabilities and delivery status

The labels below describe the repository evidence reviewed for this overview. They are deliberately conservative.

| Area | Status | Notes |
| --- | --- | --- |
| Main website / catalog preview | **Available as preview** | Static preview and illustrative catalog; sample models are not proof of live provider availability. |
| Frontend P2P workspace | **MVP in progress** | Customer, provider, and admin-facing screens exist on the P2P feature branch. |
| Accounts and API key foundation | **Backend foundation** | Auth and API-key routes are documented in the backend MVP. |
| Provider onboarding and offer review | **Backend foundation** | Application, credential, catalog, and moderation foundations are documented; operational review is still required. |
| Marketplace inference routing | **Not complete** | Do not treat the chat-completions endpoint as a live marketplace gateway. |
| Usage metering and wallet settlement | **Not complete end-to-end** | Foundations are described, but complete preflight, metering, atomic debit, and reconciliation are not yet delivered. |
| Checkout, top-ups, refunds, and payouts | **Not implemented** | Do not advertise these as available payment features. |
| Production deployment and operations | **Not verified** | Infrastructure documentation/scaffolding exists; no production deployment is asserted here. |

---

## 4. Roadmap

1. **Platform foundation** — align repository contracts, environments, database schema, authentication, and API-key lifecycle.
2. **Marketplace operations** — complete provider applications, admin review, verified model/offers, and clear provider/customer terms.
3. **Provider integrations** — implement provider adapters, credential isolation, health checks, and tested upstream connections.
4. **API gateway** — implement offer selection, request routing, timeouts, retries, error normalization, and abuse controls.
5. **Wallet and billing** — implement pricing verification, balance preflight, usage records, atomic debit, refunds/adjustments, and auditable provider payables.
6. **Production readiness** — security review, observability, rate limits, incident procedures, backups, deployment approvals, and operational support.

A capability should only be marked live after it has been implemented, tested, documented, and approved for release.

---

## 5. Provider trust and marketplace rules

- A provider or model must not be presented as **Available**, **Verified**, or **Official** without evidence and an explicit review decision.
- Before reselling or brokering an upstream API, obtain written authorization and verify the provider’s terms, permitted use, pricing, rate limits, support, and branding requirements.
- **ViLao is a provider candidate for evaluation only.** No partnership, reseller authorization, or commercial relationship is claimed by this overview.
- Keep provider credentials server-side, encrypted at rest, access-controlled, and out of frontend code, logs, screenshots, and Git history.
- Never publish real API keys, access tokens, passwords, private customer data, or production secrets in issues, commits, or documentation.
- Show clear offer status, pricing units, limits, and availability. Do not invent prices or imply upstream availability based on sample catalog entries.

---

## 6. Developer workflow

1. Choose the repository and read its README plus relevant architecture docs before changing code.
2. Check the current branch and working tree.
3. Create a focused feature branch from the agreed base branch; do not commit directly to `main`.
4. Keep changes scoped to the repository you own. Update tests and documentation with implementation changes.
5. Open a pull request with the problem, scope, test evidence, risks, and screenshots/logs where useful.
6. Wait for explicit review and approval before merging or deploying.

Example:

```bash
git clone https://github.com/wedAPI/wedAPI-Backend.git
cd wedAPI-Backend
git switch -c feat/your-change
```

Use the repository’s own README for its exact install, test, migration, and build commands. Do not assume commands or environment variables are identical across repositories.

---

## 7. Architecture and product documentation

Start with these documents in the main website repository:

- [Product plan](https://github.com/wedAPI/wedAPI/blob/main/docs/PRODUCT_PLAN.md)
- [Technical architecture](https://github.com/wedAPI/wedAPI/blob/main/docs/TECHNICAL_ARCHITECTURE.md)
- [Provider onboarding](https://github.com/wedAPI/wedAPI/blob/main/docs/PROVIDER_ONBOARDING.md)
- [Main website README](https://github.com/wedAPI/wedAPI/blob/main/README.md)

Also consult the branch-specific README and architecture docs in [Backend](https://github.com/wedAPI/wedAPI-Backend), [Frontend](https://github.com/wedAPI/wedAPI-Frontend), and [Infrastructure](https://github.com/wedAPI/wedAPI-Infra) before implementation.

---

## 8. Governance

- Feature branches and pull requests are the normal change path.
- No merge to `main`, production deployment, provider activation, or payment operation should happen without the required explicit approval.
- Keep public documentation aligned with the actual code and release state.
- Record unresolved assumptions as open questions rather than presenting them as facts.

**wedAPI is under active development.** This page is an organization-level orientation guide; repository READMEs, branch-specific docs, tests, and approved release notes remain the source of truth for implementation status.
