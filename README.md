# LeadSniper Marketplace

A multi-tenant financial lead-generation, qualification, distribution, and commerce platform for residential mortgages, business loans, commercial financing, and related professional services.

**Live site:** <https://leadsniper-marketplace.vercel.app> — auto-deploys from `main`.

## What's live now

The public SEO acquisition layer is deployed: a funding-first homepage plus eight prerendered Canadian business-funding pages, all sharing `FundingLayout` (navy/gold design system, JSON-LD structured data, lead attribution, mobile nav, and a shared assessment entry widget).

| Page | Path |
|------|------|
| Homepage | `/` |
| Business Funding Hub | `/business-funding-canada` |
| Business Line of Credit | `/business-line-of-credit-canada` |
| Equipment Financing | `/equipment-financing-canada` |
| Commercial Mortgage Rates (rates intent) | `/commercial-mortgage-rates-canada` |
| Commercial Mortgage Guide (guide intent) | `/commercial-mortgage-canada` |
| Business Acquisition Financing | `/business-acquisition-financing` |
| Working Capital Loans | `/working-capital-loans-canada` |
| CSBFP Guide | `/canada-small-business-financing-program` |

Not yet built: the assessment funnel behind the widget (`/funding-assessment`), the Convex marketplace, auth, and payments. See implementation order below.

## Getting started

```bash
npm install
npm run dev        # local dev server (astro dev)
npm run build      # astro check + astro build
npm test           # vitest (domain logic)
npm run check      # astro check + tsc --noEmit
```

## Deployment

- **Host:** Vercel project `leadsniper-marketplace`, connected to this GitHub repository — every push to `main` deploys to production automatically.
- **Adapter:** `@astrojs/vercel@^8` (pinned — v9+ requires Astro 6+; this repo is Astro 5). Do not bump without upgrading Astro.
- **Rendering:** `output: "server"` with `export const prerender = true` on every current page. SEO pages ship as static HTML; server output is reserved for the future assessment funnel and API routes.
- **Environment:** no env vars required for the current static pages. `.env.example` lists the variables for later phases (Convex, auth, Stripe, CRM).
- **Domain:** `leadsniperai.ca` is the canonical domain hardcoded in `FundingLayout` but not yet connected in Vercel.

## Content and research directories

- `src/pages/` + `src/layouts/FundingLayout.astro` + `src/components/` — the live SEO site
- `preview/` — standalone single-file HTML preview of the SEO pages with per-page production SEO specs (titles, meta descriptions, URL slugs) in comments
- `knowledge-base/` — source research (BDC, CSBFP program terms) feeding page copy
- Rate data on pages is dated **July 2026** and must be re-verified against lender published rates on a recurring cadence

## Product model

LeadSniper Marketplace supports four operating paths:

1. **Internal** — retained and managed by Mortgages by Dennis Eng or an assigned internal team.
2. **Exclusive** — sold once to one approved broker or financial professional.
3. **Shared** — sold to a controlled number of approved professionals, subject to explicit client consent.
4. **Cross-professional** — distributed as a separately consented opportunity to accountants, lawyers, benefits specialists, insurance advisors, wealth advisors, and other approved professionals.

A single source inquiry may create multiple legitimate service opportunities. Each opportunity must maintain separate consent, pricing, buyer eligibility, access control, distribution status, and outcome tracking.

## LeadSniperAI Cold Outreach MVP workstream

LeadSniperAI is the shared agent-native business-opportunity intelligence and orchestration platform. The Cold Outreach MVP is a bounded LeadSniperAI product module for creating evidence-backed, human-approved outbound campaigns for different companies, tenants, and verticals.

The initial MVP will validate one commercial workflow:

```text
Select tenant and company
→ select vertical and GTM strategy
→ discover companies and decision-makers
→ collect attributable signals and evidence
→ qualify and score prospects
→ generate a reviewable email draft
→ obtain human approval
→ reserve and execute a controlled send
→ process replies and stop future outreach
→ capture buyer criteria and commercial outcomes
```

### Initial use case

- **Tenant:** LeadSniperAI internal organization, followed by one external pilot tenant
- **Campaign owner:** configurable company within the active tenant
- **Initial vertical:** commercial-finance brokers and brokerages
- **Initial geography:** British Columbia, expandable to Canada
- **Initial channel:** email
- **Initial objective:** discover buyer demand, capture buyer criteria, and secure trial lead commitments
- **Initial sending mode:** simulated, then sandbox, then controlled production
- **Approval:** required before every first-touch message

### Product and provider attribution

| Layer | Responsibility |
|---|---|
| **LeadSniperAI CLI** | Stable agent and operator command contract for discovery, signals, evidence, scoring, campaigns, outreach, queues, replies, and system inspection |
| **Deepline and approved providers** | Company, person, decision-maker, contact, and enrichment intelligence with source, confidence, verification status, and timestamps |
| **Versioned GTM strategies** | Target market, personas, signal definitions, qualification rules, scoring, offer, message angle, and campaign success criteria |
| **Convex** | Multi-tenant operational state, authorization, campaigns, evidence, approvals, send reservations, workflows, suppression, replies, and audit history |
| **Clerk Organizations** | Authentication, organization membership, and active tenant identity context |
| **Human reviewer** | Authorization of first-touch outreach and review of uncertain evidence, compliance, or reply classifications |
| **Approved delivery provider** | Transmission of an already approved message and return of normalized delivery events |
| **Internal dashboard** | Visual operating interface to the same Convex domain functions used by the CLI |

Deepline and other providers supply intelligence inputs; they do not determine campaign policy, compliance, final qualification, message approval, or send authorization. GTM strategies define what signals matter and why. Convex remains the operational system of record for the Cold Outreach MVP.

### Signal attribution model

Cold Outreach must distinguish four levels of information:

1. **Observed signal** — directly found in a source, such as a service page, job posting, public announcement, or company profile.
2. **Interpreted signal** — a reasoned interpretation of the observation.
3. **Commercial hypothesis** — a testable proposition for outreach.
4. **Verified demand** — confirmed through a reply, qualification call, or documented commercial commitment.

A hypothesis must never be stored or presented as verified demand. Every material signal must preserve its source, observed timestamp, confidence, evidence type, and expiry or refresh requirement.

### Stable architecture boundary

```text
Human operator or approved AI agent
                ↓
LeadSniperAI CLI or internal dashboard
                ↓
Clerk organization context
                ↓
Convex public queries and mutations
                ↓
LeadSniperAI domain and GTM policy services
                ↓
Convex internal functions and durable workflows
                ↓
Deepline / enrichment / AI / delivery adapters
                ↓
Normalized evidence, delivery events, replies, and outcomes
```

The Cold Outreach MVP does not require the legacy FastAPI application to operate. `LeadSniper-3.0` remains a reference and migration source for useful discovery, enrichment, evidence, scoring, and CLI concepts. New cold-outreach state and workflows are implemented in this repository through approved Convex patterns.

### Branch and governance relationship

- `feature/GOV-001-mvp-governance-foundation` — shared repository governance, approved sources, agent contracts, TDD, CI, security, and review controls
- `feature/COLD-001-buyer-acquisition-mvp` — Cold Outreach MVP integration branch, based on the governance branch
- Future `feature/COLD-*` branches — bounded vertical slices for tenancy, buyer intelligence, campaigns, approval, controlled sending, and replies

Cold-outreach implementation cannot bypass Phase 0A governance or Phase 0B engineering gates. Production sending cannot be enabled until tenant isolation, approval, suppression, idempotency, webhook, and reply-stop tests pass independent review.

### Explicit non-goals for the first MVP

- Autonomous first-touch sending
- High-volume email blasting
- Unverified or guessed contact sending
- Multi-channel LinkedIn, WhatsApp, or SMS campaigns
- Stripe lead resale and marketplace commerce
- Multiple production verticals before the first workflow is validated
- Treating provider assertions or AI inferences as verified facts
- Duplicating business rules separately in the CLI and dashboard

The CLI and dashboard must call the same Convex domain services, policies, and state-transition functions.

## Platform architecture

```text
Consumers and business owners
              ↓
Astro financing website
              ↓
Lead intake, consent, attribution, and qualification
              ↓
Atomic CRM / Supabase internal opportunity record
              ↓
Routing and opportunity discovery
        ┌─────┴──────────────┐
        ↓                    ↓
Internal financing       Convex marketplace
        ↓                    ↓
Dennis and team          Verified professionals
                             ↓
                 Exclusive / shared / related leads
                             ↓
                   Stripe purchase and access
                             ↓
                     Outcome and revenue tracking
```

The marketplace architecture above remains the broader product roadmap. The Cold Outreach MVP is a separate Convex-based buyer-acquisition workstream that validates demand before opportunity generation and marketplace distribution are expanded.

## Core technology

- **Astro + TypeScript** — public SEO website, landing pages, financing education, and marketplace application shell
- **React islands** — calculators, conditional forms, real-time marketplace inventory, dashboards, and buyer workspaces
- **LeadSniperAI CLI** — deterministic agent and operator commands with structured output and a stable command contract
- **Deepline and approved intelligence providers** — company, person, contact, and signal inputs behind provider adapters
- **Atomic CRM + Supabase** — existing internal contacts, companies, opportunities, pipelines, tasks, activities, referrals, and funded outcomes outside the Cold Outreach MVP source-of-truth boundary
- **Convex** — Cold Outreach multi-tenant operational backend plus marketplace organizations, profiles, listings, matching, reservations, purchases, access, and real-time workflows
- **Clerk** — authentication and organization membership
- **Stripe** — verified payments, lead purchases, refunds, credits, and future subscriptions
- **Google Cloud** — private document storage, secure processing, Cloud Run integrations, analytics, and AI services
- **Open Knowledge Format** — structured domain knowledge for agent retrieval and reusable financing playbooks

## System ownership boundaries

### LeadSniperAI Cold Outreach and Convex own

- Cold-outreach tenants, members, settings, and permissions
- Companies running campaigns
- Vertical and GTM strategy versions
- Campaigns and campaign prospects
- Signal observations and attributable evidence
- Buyer profiles, criteria, qualification events, and scores
- Message drafts, reviews, approvals, and approval expiry
- Suppression, send eligibility, send reservations, and outreach events
- Reply events, classification, follow-up stops, and audit history
- Provider-call state and durable workflow execution

### Atomic CRM and Supabase own

- Existing internal contacts and companies outside the Cold Outreach operational workflow
- Internal mortgage, business-loan, and commercial-financing opportunities
- Financing pipelines, tasks, notes, and activities
- Lender submissions and funded outcomes
- Internal referral relationships
- Downstream CRM records created after an approved Cold Outreach handoff

### Convex marketplace owns

- Marketplace users and organizations
- Professional verification and service territories
- Sanitized lead inventory
- Exclusive and shared availability
- Matching and buyer eligibility
- Reservations, purchases, and access grants
- Lead delivery, outcomes, refunds, and buyer performance

Cold Outreach, Atomic CRM, and the Convex marketplace must not become competing systems of record. Data crosses boundaries only through documented adapters, events, exports, or approved handoffs.

## Interpretive Contextual Workspace Method

Development is governed by an agent-oriented filesystem workspace. Claude Code and subagents must use repository context, workstream, task, handoff, evaluation, and memory folders rather than relying on one large transient prompt.

The required execution cycle is:

```text
Intent
→ Context
→ Interpretation
→ Plan
→ Execution
→ Verification
→ Handoff
→ Durable memory
```

The planned workspace structure is:

```text
.workspace/
├── 00-governance/
├── 01-context/
├── 02-intent/
│   └── goals/
├── 03-architecture/
├── 04-workstreams/
├── 05-agents/
├── 06-tasks/
├── 07-handoffs/
├── 08-decisions/
├── 09-evaluations/
├── 10-memory/
├── 11-runbooks/
├── templates/
└── 99-archive/
```

Each subagent must have a bounded role, approved writable directories, explicit inputs and outputs, required tests, escalation conditions, and a formal handoff. Agents may not mark their own work independently verified.

## Claude Code `/goal` workflow

`/goal` converts an approved business or technical outcome into:

- A durable goal record
- Measurable success criteria
- Explicit constraints
- A dependency-aware task graph
- Specialist subagent assignments
- Evaluation and closure evidence

Goals are stored under `.workspace/02-intent/goals/GOAL-####-description/`. Every task created from a goal must link back to it. A goal is not complete until required tasks are approved, evidence supports its success criteria, open risks are documented, handoffs are complete, and durable memory is updated.

Example:

```text
/goal Implement Phase 0A of the Interpretive Contextual Workspace Method.
Create workspace folders, eight subagent contracts, templates, governance files,
a task register, and independent review evidence. Do not create application code,
database schemas, or production cloud resources.
```

## Claude Code `/loop` workflow

`/loop` provides controlled iterative improvement for one approved task. It may refine code, tests, documentation, architecture, or user experience only within the task's permitted scope.

Each loop must define:

- Parent task
- Exact objective
- Acceptance criterion
- Allowed and prohibited directories
- Required tests
- Maximum iterations
- Stop and escalation conditions

Default limits are five iterations, two repetitions of the same failed approach, and one architecture-changing iteration before ADR review. Open-ended loops are prohibited.

Each iteration must make one bounded change, run checks, and record evidence. The loop stops when criteria pass, its limit is reached, scope would expand, an ADR must change, or security, consent, privacy, authorization, payment, credential, or dependency uncertainty requires review.

Example:

```text
/loop TASK-0004 Improve the listing sanitizer until all protected-data tests pass.
Maximum four iterations. Modify only the sanitizer package and its tests.
Stop and escalate if the public listing contract must change.
```

The full requirements are documented in [Claude Code Goal and Loop Workflows](docs/CLAUDE_GOAL_LOOP_WORKFLOWS.md).

## Initial subagents

Phase 0A will define these initial agents:

1. Orchestrator
2. Product architect
3. Astro website agent
4. Atomic CRM and Supabase agent
5. Convex marketplace and Cold Outreach agent
6. Stripe commerce agent
7. Security and privacy reviewer
8. Test and integration agent

Additional agents may be introduced only when their scope and boundaries are documented.

## Required implementation order

### Phase 0A — Agent workspace foundation

Create the Interpretive Contextual Workspace Method, `/goal` and `/loop` runbooks and templates, governance rules, context files, workstreams, agent contracts, task templates, handoff templates, ADRs, evaluation records, and durable project memory.

No application feature or database schema work should begin until Phase 0A is reviewed and approved.

### Phase 0B — Engineering foundation

Create the monorepo, shared tooling, TypeScript configuration, testing, continuous integration, environment templates, documentation, and implementation status tracking.

### Cold Outreach MVP phases

After Phase 0A and Phase 0B pass independent review:

1. Clerk and Convex tenant foundation
2. Company, vertical, GTM strategy, signal, and evidence model
3. Buyer, decision-maker, contact, and criteria model
4. Campaign and prospect orchestration
5. Evidence-grounded message generation and human approval
6. Suppression, send reservation, simulated sending, and idempotency
7. Delivery webhooks, replies, follow-up stops, and buyer-criteria capture
8. Internal dashboard, CLI completion, pilot, and acceptance review

### Marketplace phases

1. Public Astro website
2. Lead intake and Atomic CRM
3. Convex marketplace foundation
4. Exclusive and shared lead commerce
5. Cross-professional opportunities
6. Outcomes, refunds, and buyer performance
7. Secure documents and AI services

## Delivery principles

- Consent and purpose limitation are first-class data.
- Shared distribution requires explicit multiple-professional consent.
- Cross-professional opportunities require separate related-services consent.
- No personal contact data is exposed in marketplace previews.
- Lead access is granted only after authoritative server-side payment confirmation.
- Every assignment, view, reservation, purchase, export, delivery, outreach send, reply, and status change is auditable.
- Authorization is enforced server-side in Supabase, Convex, API services, and document access.
- Sensitive documents are stored privately and are not automatically released through a lead purchase.
- Cold Outreach first-touch messages require current human approval.
- Provider data preserves source attribution, timestamps, confidence, and verification state.
- Signal interpretation and commercial hypotheses are not represented as verified demand.
- Suppression, idempotency, campaign status, approval, and prior-reply checks occur immediately before sending.
- Durable architectural changes are recorded through Architecture Decision Records.
- A task is not complete until tests, documentation, handoff, and independent evaluation are complete.
- `/goal` and `/loop` may organize and refine work, but they cannot bypass governance or expand agent permissions.

## Repository status

The public Astro SEO website (homepage + eight Canadian business-funding pages) is implemented and deployed to Vercel with continuous deployment from `main`. Domain logic scaffolding (`src/domain/distribution.ts`) and the Convex schema exist with passing tests.

The Cold Outreach MVP has a dedicated integration branch, `feature/COLD-001-buyer-acquisition-mvp`, based on `feature/GOV-001-mvp-governance-foundation`. The workstream is documentation- and governance-gated; product implementation has not yet been authorized beyond the approved Phase 0A and Phase 0B foundation.

Next implementation milestones:

1. **Phase 0A governance workspace** — complete repository governance, source-of-truth, dependency, agent, task, handoff, ADR, evaluation, and review controls.
2. **Phase 0B engineering foundation** — complete TDD, Convex testing, CI, type checking, linting, secret scanning, and parallel-agent worktree controls.
3. **Cold Outreach first vertical slice** — one tenant, one company, one vertical, one campaign, five manually entered prospects, evidence, draft approval, simulated send, reply, and follow-up stop.
4. **Assessment funnel** — the intake flow behind the `#assessment` widget (`/funding-assessment`), carrying `window.__leadAttribution` (keyword, landing page, amount band) into structured intake with consent capture.
5. **E-E-A-T completion** — real reviewer byline, attributed testimonials, and author/credentials page (placeholders are marked `TODO PRODUCTION` in `src/components/AssessmentWidget.astro`).

## Documentation

- [Claude Code Execution PRD](docs/CLAUDE_CODE_EXECUTION_PRD.md)
- [Interpretive Contextual Workspace Technical Requirements](docs/TECHNICAL_REQUIREMENTS_INTERPRETIVE_CONTEXTUAL_WORKSPACE.md)
- [Claude Code Goal and Loop Workflows](docs/CLAUDE_GOAL_LOOP_WORKFLOWS.md)
- [Product Requirements](docs/PRD.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Claude Code instructions](CLAUDE.md)
- [Implementation backlog](docs/BACKLOG.md)
- [Cold Outreach workstream issue #28](https://github.com/Ksdeng1559/LeadSniperMarketplace/issues/28)
- [Governance and engineering epic #19](https://github.com/Ksdeng1559/LeadSniperMarketplace/issues/19)

## First Claude Code instruction

```text
/goal Implement Phase 0A and Phase 0B foundations for the LeadSniperAI Cold Outreach MVP.

Use this repository as the authoritative product repository and preserve the existing
Astro public website. Implement repository governance, approved-source controls,
agent contracts, task and handoff templates, ADRs, independent evaluation, TDD,
Convex testing, CI, secret scanning, and branch-safe parallel worktrees.

Do not implement production sending, provider integrations, Clerk tenancy,
marketplace commerce, or autonomous outreach until the governance and engineering
foundations pass independent review.
```
