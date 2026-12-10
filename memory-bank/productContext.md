# Product Context — pharmacy

## Why it exists

Eupry wants to sell to pharmacies. Fridge setup in the Eupry system must be as seamless as possible, so a sales rep can do it during the sales visit (owner, 2026-12-07).

## Baseline (current state)

- **2026-12-07 — Sales reps do no setup today.** Fridge/account setup is not part of the pharmacy sales visit. (owner)

## Observed use cases

- None yet. Add real, observed usage here as it happens — not hypothetical use cases.

## Ideas under exploration (not decided)

- iPad app: scan loggers, add them to an account, place them in the fridge, capture the pharmacy contacts' info.
- Loss analysis: find the main reason Eupry loses pharmacies.

## Loss analysis (2026-12-07)

Question: why does Eupry lose pharmacies, and what is the gap with the current product?

**Sources** (DWH, read-only; pharmacy = `dbo.Company.icp_industry` / `dbo.Deal.icp_industry_sync` = 'pharmacy'):
- `dbo.call_transcript`: 110 calls with 800+ chars, read in full (2026-04 to 2026-12; ~83 with real content). Mostly BD prospecting; ~33 are US VitalCare franchise sites.
- Lost deals: all 89 `Closed lost` deals (2020–2026) with free text, notes, call/meeting logs and incoming emails (`views.hubspot_deals`, `dbo.Engagement`).
- `dbo.Ticket`: 2,161 tickets on 94 pharmacy companies, incl. 84 termination tickets (~44 pharmacy cases). 42% of tickets are from one Danish umbrella company.
- No Fathom meeting transcript (`dbo.meeting_transcript`) matched a pharmacy domain.

Baseline numbers: 438 pharmacy deals, 332 won, 89 lost (~79% win rate on closed deals). The win rate is high; losses come at three points: before the deal (prospects say no), at the deal (lost after quote), and after the deal (churn).

### Where and why we lose

| Point | Main reasons (evidence count) |
|---|---|
| Before the deal (calls) | Incumbent system works or contract lock-in (~29 companies; SoniQ, SmartSense/DigiSense, Securitas, Monnit, Vaisala). Price vs cheap tools and no price without a meeting (~20, overlapping). Decision maker not on the call: owner, chain, PE group (~26). Rep cannot answer technical questions (5). We were slow; the last vendor seen won (6). |
| At the deal (89 lost deals) | Price vs a cheaper vendor (~22). No need now: regulation, timing (~18). Status quo / switching effort (~13). Subscription-only model, wish to own hardware, 3-year binding (~7). DIY mapping with own loggers (~7). Real product gaps (~15 deals; the lost-reason code records only 1). Almost all losses happen after the quote. |
| After the deal (churn, tickets) | Product reliability: connectivity, alarms, hardware (~8 termination cases, incl. a 7-branch owner, ticket 3904765885). Ownership change of Danish pharmacies (6). Site closure or less need (~8). Switch to competitor (3). Price (1–3). ~20 terminations give no reason; support asks why in 1 case. |

### Concrete product and offer gaps (ranked by evidence across sources)

1. **Connectivity is not reliable and depends on WiFi.** Offline/connection tickets: 302 on 42 companies; basestation/WiFi: 198 on 35. No cellular fallback: when power or WiFi goes, the customer only gets "WiFi lost" (call 490303363262; deal 165751475440 chose a device "which will not require Wi-Fi"). Trial loggers "lost connection overnight" (deal 549150844149). Top controllable churn reason.
2. **Alarm noise and no alarm escalation.** 150 alarm tickets on 27 companies; connection alarms "day and night" (CSAT 1362269930735). Requests: SMS then phone-call escalation, repeat alarms, time-based rotas, upload more often than every 12 h (deal 5612401912; ticket 685206744250).
3. **Offer model and price transparency.** Subscription only, no option to own hardware, 3-year binding (deal 549150844149: "subscription works out to a higher cost over 3–5 years"). Cannot match €30 disposable loggers or 80 CHF recalibrated thermometers for small pharmacies (calls 541727537400, 521058059474). No price on the website and reps refuse quotes without a meeting (calls 509972817083, 556720440560, 553675275471).
4. **The annual calibration swap is work for the customer.** 441 tickets on 41 companies (missing loggers in kit, no return label, logger dead after swap). The certificate shows no calibration expiry date, which customers ask for (calls 520501476580, 531483876538).
5. **Hardware and sensor problems.** External sensor/probe: 296 tickets on 44 companies; battery: 137 on 31; firmware 1.1.14 forced replacements (tickets 220881144019, 221037454547). Logger feels "light… like a vape pen" (deal 549150844149).
6. **Software is rigid.** Preset sensor names cannot be changed, profile setup "didn't make sense" (deal 549150844149); customer cannot set the measuring/upload interval (deal 5612386260).
7. **Missing sensor scope.** Room pressure (absolute/differential) for USP 800 rooms; a 14-sensor project lost (call 506574647505, deal 513627664612). High-temperature (oven/autoclave) mapping for 503A pharmacies (calls 535626480861, 542841608385).
8. **Process gaps around the product.** Ownership change: new owners inherit a contract they did not sign (tickets 1508361165, 227793672395). Termination: alarms continue after return, no confirmation, kits still sent. Onboarding: median ~66 days from ticket to completed (n=16). Delivery: 3–4 weeks (call 551529261294).

### What a fast on-site setup by the sales rep solves

| Gap | On-site setup helps? |
|---|---|
| Switching effort ("too much to reinstall everything", call 516442446063) | Yes |
| Onboarding wait (~66 days) and delivery wait (3–4 weeks) | Yes, if the rep carries pre-calibrated stock |
| First WiFi, basestation and placement problems | Yes, at install; not later drops |
| No price without a meeting | Yes, if the rep can quote on the spot |
| Decision maker absent | Partly, if the owner is there |
| Expected an in-person visit (call 536586376405) | Yes |
| Reliability after install, alarm noise, calibration swap | No (product work) |
| Price vs cheap tools, subscription model | No (offer work) |
| Incumbent contract lock-in | No; capture the contract end date and come back |

Counter-evidence: deal 8511016429 was offered online setup with pre-connected loggers and still chose the system it knew.

### Implications for the brainstorm

- An on-site setup flow wins the switching-effort, speed and first-install problems. It does not fix the churn driver: connectivity and alarm reliability after install. Both are needed.
- The setup flow can collect data we now miss: current vendor, contract end date, decision maker, WiFi/coverage check at install.
- Data quality: lost-reason codes under-record product gaps; the `competitor` field is not maintained after 2021; `identify_pain` and `decision_criteria` are empty on all lost deals; terminations rarely record a reason.

### Competitor deep dive: SmartSense by Digi (2026-12-10)

- **Which company**: SmartSense by Digi International, also called DigiSense (call 513111057624: "the smart sense by digi"). **Disruptive Technologies (Norway) is now part of SmartSense**: Digi signed the acquisition on 2026-09-30 and closed it on 2026-11-24 ($130M; Digi FY2026 10-K, Business Wire). DT adds small, low-power sensors with up to 15-year battery life and gives SmartSense its first real European presence (customers in 25+ countries).
- **DT in our data** (names it directly; all before or near the acquisition): 1 deal (11187523042, Nordic logistics, 2024, lost on price: "much cheaper, we can't compete") and 2 US hospital calls (503059908812, 544140086508: hospitals switched to DT from Mesa Labs and from SoniQ). No pharmacy call or deal names DT.
- **Implication**: the US pharmacy incumbent (SmartSense) now also owns the low-price sensor that beat us in the Nordics. Expect SmartSense/DT in European pharmacy deals, where Eupry's pharmacy base is (Nordics 42 of 89 lost deals).
- **Evidence**: 17 recorded pharmacy calls name SmartSense/DigiSense (2026-05 to 2026-09), almost all US VitalCare franchise sites from one outbound campaign. No closed-lost deal records SmartSense. "Losing" here = we do not displace the incumbent.
- **Why they stay with SmartSense**:
  1. It works; no reason to change (515110770902 "haven't really had any issues… they have an app"; 516277692617; 512893892812).
  2. Corporate recommendation: sites use the system "recommended by corporate" and would follow corporate again (512893892812, 515110770902).
  3. Lock-in: hardware bought, contract signed or renewed, multi-site groups must switch together (513222513878, 514905403594, 515109238005 "year three", PE group of 4 sites).
  4. Product gap: SmartSense has a cellular connection; Eupry is WiFi only and cannot show the temperature in a power or WiFi outage (490303363262).
  5. Our pitch does not hold: reps said DigiSense is temperature only and alerts only on a PC; customers said it has humidity (513111057624) and an app (515110770902). Price is the only clear lever, and customers often do not know what they pay.
  6. The rep can only reach a staff member, not the owner who decides (512893892812, 513928628429).
- **5-year calibration (SmartSense/DT advantage)**: DT advertises a 5-year calibration certificate for healthcare (disruptive-technologies.com/healthcare); its support article gives max drift 0.04 °C/year with optional 5-point calibration. A US hospital on DT confirms "a five year NIST certificate from Disruptive" for regular fridges and freezers; ultra-cold and ambient/humidity stay at 1 year (call 544140086508, 2026-11-12). The customer called this "awesome" for the number of fridges they manage. Eupry's annual calibration swap causes 441 tickets on 41 pharmacy companies (gap 4 above). The pharmacy calls about SmartSense/DigiSense (pre-acquisition hardware) do not mention 5-year calibration. Open: is DT's certificate NIST-traceable or accredited? The web pages do not say; only the customer calls it "NIST".
- **Data gap**: no SmartSense profile in Eupry's competitor library (generated 2026-10-22, before the deal closed), and no record of the Digi–DT acquisition; reported to the DWH team on 2026-12-10.

### Limits

Call transcripts cover 2026 only and are mostly prospecting, not closed losses. Ticket theme counts use keywords and overlap. Ticket volume is dominated by Danish pharmacies. Counts marked "~" are approximate.

## Adoption path

Open item — not yet defined. Expected path: sales reps use the flow on pharmacy visits during the GTM push.
