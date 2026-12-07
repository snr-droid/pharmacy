# Active Context — pharmacy

Newest first. Update at every milestone, not batched at session end. This file is the compaction-recovery anchor: current state machine position and loose conversational context land here (per WORKFLOW.md §2).

## 2026-12-07 — Operating model added

- Owner direction: replicate the Flatpay model. One rep drives around and sets up customers and devices on site. After the visit, the customer is self-running.
- Recorded in `projectbrief.md#Operating model`.
- Phase: still **brainstorm**. No state machine task in progress.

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
- **Self-running scope** — define what "self-running" means after the visit: customer onboarding to the Eupry app, alarm setup, logger and calibration renewal, billing, support. Each item that still needs Eupry staff breaks the model.
- **One-visit completeness** — list all steps that must finish during the visit (contract, account, contacts, loggers, placement, first reading check).
- **Hard constraints** — no security/compliance constraints were given. Confirm if pharmacy contact data or GDPR rules apply when the flow collects contact info.
