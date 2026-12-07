# Active Context — pharmacy

Newest first. Update at every milestone, not batched at session end. This file is the compaction-recovery anchor: current state machine position and loose conversational context land here (per WORKFLOW.md §2).

## 2026-12-07 — Task: find why Eupry loses pharmacies

- State: **APPROVAL**, cycle 1. Owner redirected scope: deeper dive on call transcripts + concrete product gaps. Findings in `productContext.md#Loss analysis (2026-12-07)`.
- Key result: losses come before the deal (incumbent lock-in, price, no quick price), at the deal (price, subscription model) and after the deal (connectivity/alarm reliability is the top controllable churn reason). On-site setup fixes switching effort, speed and first install, not reliability.
- Discovery (DWH, read-only): pharmacy deals use `dbo.Deal.icp_industry_sync = 'pharmacy'` (438 deals: 332 won, 89 lost, rest open/other). Top coded lost reasons: Expensive, Parked/not mature, Lost to competitor, Lost contact.
- Scope: both lost deals and churned customers.

## 2026-12-07 — Workflow initialized (interview mode)

- Memory bank filled from the owner interview. No code exists.
- Reporting rule set in `CLAUDE.md:5` / `AGENTS.md:5`: ASD-STE100 Simplified Technical English.
- Phase: **brainstorm**. No state machine task in progress.

## Open items

- **Stack** — undecided. An iPad app is an idea, not a decision.
- **Hosting/deploy target** — local only for now; target undecided.
- **Eupry system integration** — how a new flow creates accounts and adds loggers in the Eupry system (API, admin UI, other) is unknown.
- **Loss analysis** — main reason Eupry loses pharmacies is unknown. Needs data (deals, churn, sales rep input).
- **Adoption path** — how sales reps get and start to use the flow is not defined.
- **Hard constraints** — no security/compliance constraints were given. Confirm if pharmacy contact data or GDPR rules apply when the flow collects contact info.
