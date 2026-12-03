# A/B Experiment Brief — RouteLogic Velocity (B2B)

> **Module 5 · ★ Deliverable 5.** Scenario 2: **RouteLogic Velocity** (B2B · Risk: Usability).
> Validates **B3 · Shift Handoff Wizard** ([PRD](https://gustavsoderlin.github.io/pm-final-project/04-roadmap/prd.html) · [Live Prototype](https://gustavsoderlin.github.io/pm-final-project/04-roadmap/prototype.html)) before general release.

## Overview

Before committing engineering capacity to general release and the Next-lane roadmap (`B6`, `B11`, `B9`, `B2`), we will run a **28-day depot-cluster A/B test** isolating **B3 · Shift Handoff Wizard** against the current manual handoff flow on an identical baseline. Cluster randomization at the **depot / fleet level** prevents Shift A and Shift B leads at the same depot from landing in different arms and contaminating handoff behavior.

## Parameters

| Parameter | Decision |
|---|---|
| **Feature under test** | **B3 · Shift Handoff Wizard** (async 3-step exception-only handoff with Audit Guard & immutable waybill receipt) |
| **Persona** | **Fleet Coordinators (Shift A & Shift B dispatch leads)** at regional enterprise logistics fleets (40+ stops/day) |
| **Expected outcome** | Coordinators complete shift handoffs inside RouteLogic rather than abandoning to WhatsApp threads and 20-minute phone reconciliations |
| **Primary success metric** | **Shift Handoff completion rate** (% of shifts with a completed, signed in-app handoff before shift close) |
| **Baseline rate** | **31%** of shifts completed in-app (69% abandon after route assignment; median duration **11.3 min** vs. **4.5 min** benchmark) |
| **Guardrail metric** | **Compliance audit record completeness** (zero unverified holds verbally bypassed) |
| **Guardrail boundary** | Must not drop below **99.5%** (max **−0.5 pt** drop from ~100% baseline) |
| **Second guardrail** | **Manager Financial Reporting CSAT** — must stay **≥4.3 / 5.0** (baseline **4.5 / 5.0**; max **−0.2 pt** drop) |
| **Minimum Detectable Effect (MDE)** | **+15 percentage points** (`31% → 46%` statistical ship floor; pilot north-star target remains `≥65%`) |
| **Sample size per arm** | **164 shifts per arm** (**328 shifts total**, 80% statistical power, two-proportion z-test at `p < 0.05`) |
| **Traffic split** | **50 / 50** randomized by **depot / fleet cluster** (preventing cross-shift spillover between Shift A and Shift B) |
| **Test duration** | **28 days (4 full weekly shift cycles)** — covers weekday volume spikes, weekend rotations, and shift-lead handovers |
| **Significance threshold** | **p < 0.05 (95% confidence)** |

## Control vs. Variant

- **Control (A):** Current RouteLogic post-assignment workflow. After assigning routes (`71%`), Fleet Coordinators manually inspect every route, complete lengthy compliance steps (`14.6 min` vs. `3.0 min` benchmark), and attempt an unguided shift handoff (`11.3 min` median) — resulting in **69% abandonment** and heavy reliance on WhatsApp groups ("the real system") and 20-minute phone reconciliations (`31 min/day` of manual workarounds).
- **Variant (B):** **B3 · Shift Handoff Wizard** standalone (3-screen clickable workflow):
  1. **Dispatch Board Entry:** Shift changeover stage with proportional fleet-composition bar (cleared / critical holds / advisory) and a single primary handoff CTA that locks to *View handoff receipt* post-sign-off.
  2. **Exception Triage & Sign-Off Workbench:** Auto-populated 18-route snapshot with cleared routes collapsed, exception-only ledger requiring an action note (`≥8 chars`) and Carry Over / Escalate decision per critical hold, **Audit Guard** blocking verbal resolution of unverified compliance/POD holds, stale-sync (`>15 min`) warning state, and roster-preselected Shift B lead.
  3. **Signed Handoff Record (Waybill Receipt):** One-way async sign-off generating an immutable timestamped audit seal, recorded exception decisions, and append-only post-sign-off addenda (no live 2-way chat required).
- **Held constant (isolation check):** **B3 standalone** on an identical baseline — both Control and Variant depots run the exact same Dispatch Board version, existing compliance feed, driver mobile app, Manager Financial Reporting module, CS support cadence, and shift schedules. **B1** (One-Click Compliance Checklist) and **B5** (Step Progress Indicator) are held out of the A/B isolation window so lift is cleanly attributable to B3 (with secondary tracking on median handoff duration `11.3 min → ≤4.5 min`, Screen 2 exception drop-off rate, and Shift B receipt open rate).

## Hypothesis

> I believe that **B3 · Shift Handoff Wizard (exception-only async 3-step handoff with Audit Guard)** for **Fleet Coordinators at regional logistics fleets** will result in **completing shift handoffs inside RouteLogic instead of WhatsApp and phone calls**, as measured by a **≥ +15 percentage point lift** (statistical floor `31% → 46%`, pilot scale target `≥65%`) in **Shift Handoff completion rate** within **28 days (4 weekly cycles)**. We will protect **Compliance audit record completeness (≥99.5%)** and **Manager Financial Reporting CSAT (≥4.3 / 5.0)** throughout the test.

## Shipping criteria & decision rule

- **Ship (Proceed to Tier M GA):** Shift Handoff completion rate improves by **≥ +15 pts** at **p < 0.05** (`≥46%` minimum statistical bar; pilot scale target `≥65%` and median duration trending toward `≤4.5 min`) **AND** Compliance audit completeness stays **≥99.5%** **AND** Manager Financial Reporting CSAT stays **≥4.3 / 5.0** after **28 days**.
- **Iterate:** Direction is positive (`+5 to +14 pts`) or Screen 2 (Exception Triage) drop-off exceeds `35%` despite high CTA engagement (`>70%`) — inspect Audit Guard copy, quick-note chips, and stale-sync (`>15 min`) friction before re-testing.
- **Kill / Pivot:** Primary metric shows no improvement or moves negatively, OR either guardrail breaches its floor (`<99.5%` audit completeness or `<4.3` Manager CSAT) — halt rollout and pivot to fixing upstream driver capture reliability (`B11` / `B6`) first.
- **No peeking rule:** The read date is fixed at **Day 28** (end of Week 4). Only automated guardrail circuit-breakers (audit completeness `<99.5%` or critical sync outage) are monitored continuously; primary outcome decisions wait for the full 4-week cycle.

## Findings & decision _(pre-launch — to be completed at Day 28)_

_Pending 4-week depot-cluster pilot execution (`≥328` shifts across Control and Variant depots). Decision will directly gate Phase 2 of the Module 6 Tier M Targeted GTM launch._
