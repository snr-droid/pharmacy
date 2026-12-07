# Todo

Per CLAUDE.md: plans land here as checkable items before implementation starts. Mark items complete as you go; add a review section when done.

## Current task

## Plan: Find why Eupry loses pharmacies (state: BUILD, cycle 1)

Owner change 2026-12-07: deeper dive on call transcripts; output = concrete gaps with the current product.

Sources (DWH, read-only; pharmacy = `dbo.Company.icp_industry` / `dbo.Deal.icp_industry_sync` = 'pharmacy'):
- `dbo.call_transcript`: 133 calls with pharmacy companies (2026), 80 >= 2,000 chars. No Fathom meeting transcript matched a pharmacy domain.
- Lost deals (89): coded reason, free text (37), NOTE 102, MEETING 38, CALL 132, INCOMING_EMAIL 334.
- `dbo.Ticket`: 2,161 tickets on pharmacy companies (support, onboarding, termination).

- [ ] 1. Call transcripts, even ids (agent).
- [ ] 2. Call transcripts, odd ids (agent).
- [ ] 3. Lost-deal history: free text, notes, meetings, incoming email (agent).
- [ ] 4. Tickets: terminations, recurring product problems, NPS/CSAT, onboarding time (agent).
- [ ] 5. Synthesis: rank gaps with evidence; mark what a fast on-site setup can solve.
- [ ] 6. Write findings to `productContext.md#Loss analysis`; summary in chat.

## Review
(after completion)
