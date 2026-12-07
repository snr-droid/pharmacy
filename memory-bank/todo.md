# Todo

Per CLAUDE.md: plans land here as checkable items before implementation starts. Mark items complete as you go; add a review section when done.

## Current task

## Plan: Find why Eupry loses pharmacies (state: PLAN, awaiting approval, cycle 0)

Scope: (A) lost deals = HubSpot deals with `dbo.Deal.icp_industry_sync = 'pharmacy'` and `StageLabel = 'Closed lost'`; (B) churned customers = pharmacy accounts with ended subscriptions and no successor (`logger.subscription`, interim churn rules).

- [ ] 1. Lost deals: loss rate per year, market, deal source, deal size, product type, partner deal, owner.
- [ ] 2. Lost deals: coded reasons (`lost_deal_reasons_new`), free text (`lost_reason__elaborate_if_relevant`), `competitor`.
- [ ] 3. Churn: link pharmacy deals to accounts (`logger.order.deal_id`), count churned accounts and MRR per year and market, churn type label (`churn_reason`, CAUTION), tenure.
- [ ] 4. Qualitative: read call/meeting transcripts and notes on a sample of lost and churned pharmacies.
- [ ] 5. Synthesis: rank reasons with evidence; mark which reasons a fast on-site setup can address.
- [ ] 6. Write findings to `productContext.md#Loss analysis`; summary in chat.

## Review
(after completion)
