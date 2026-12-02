# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## High-level product roadmap

**Interactive roadmap:** [gustavsoderlin.github.io/pm-final-project/04-roadmap/roadmap.html](https://gustavsoderlin.github.io/pm-final-project/04-roadmap/roadmap.html)

The roadmap is drawn as a route map. Each line is an outcome for Fleet Coordinators, and it ends at the number it has to reach. Stations on a line are the features that move it. Now is the 4-week pilot with 3 accounts. Next is general release. Later is direction only, not a commitment.

### Anchors

- **Goal:** Stop complexity churn in enterprise fleets. 4 of the last 5 lost accounts left because the product got too complex.
- **Crux:** Every stakeholder request shipped, so the core Coordinator flow got slower until teams moved their work to WhatsApp and paper.
- **Hard no during the pilot:** No new manager analytics or training content.
- **Primary metric:** Shift handoff completion, 31% → ≥65%.

### Outcome routes

| Route | Outcome | Today | Target |
|---|---|---|---|
| R1 Compliance in minutes | Coordinators clear compliance checks without re-keying what the system already knows | 14.6 min (benchmark 3) | ≤7.0 min |
| R2 Handoffs that happen | Every shift ends with a complete handoff in the app, not in a WhatsApp thread | 31% complete | ≥65% |
| R3 Drivers back on the system | Drivers confirm stops in the app, so Coordinators stop chasing updates | 31 min a day of workarounds | ≤15 min a day |

### Prioritisation (value vs effort, 1–5)

High value is 4 or more. Low effort is 2 or less.

| Lane | Item | Route | Value | Effort | Quadrant | Why | Change from AI baseline |
|---|---|---|---|---|---|---|---|
| Now | B1 One-Click Compliance Checklist | R1 | 5 | 2 | Quick win | The check takes 14.6 min against a 3 min benchmark, and the funnel breaks here (71% assign, 48% log compliance) | |
| Now | B3 Shift Handoff Wizard | R2 | 5 | 3 | Major project | Only 31% complete a handoff (11.3 min against 4.5). This is the primary metric step. Depends on B1 | |
| Now | B5 Step Progress Indicator | R2 | 3 | 1 | Fill-in | 69% drop off after assigning routes with no sense of what is left. Costs days | Moved from fill-in to Now |
| Now | T1 Driver message log (experiment) | R3 | 3 | 1 | Experiment | Sizes the driver data gap before committing engineers to B11. Run by the CS lead for 2 weeks | Added |
| Next | B6 Driver Alert Notifications | R3 | 4 | 2 | Quick win | Reroutes take 8–15 min to reach drivers, so WhatsApp is the real system | Value 3 → 4 |
| Next | B11 Offline 1-Tap Delivery Confirmation | R3 | 4 | 3 | Major project | 3 taps across 3 screens, blank route offline, 5 of 7 drivers carry paper. Depends on T1 | Added from discovery |
| Next | B9 Compliance Audit Trail Export | R1 | 3 | 2 | Fill-in | Guardrail: once checks get faster, auditors need proof nothing was skipped | |
| Next | B2 Smart Daily Report Auto-Fill | R2 | 3 | 3 | Time sinker | 18% file the report (9.7 min against 3). Waits until handoff works | |
| Later | B4 Mobile-First Coordinator Dashboard | R2 | 3 | 4 | Time sinker | Right direction, too big for two engineers in a 4-week pilot | Value 4 → 3 |
| Later | B7 Contextual AI ETA Display | R3 | 2 | 3 | Time sinker | Only 11% of drivers use AI ETAs today. Moves neither compliance nor handoff | |

### Cut

| Item | Value | Effort | Requested by | Why we cut it |
|---|---|---|---|---|
| B8 Fleet Analytics Manager View | 1 | 4 | Sales | Managers already rate reporting 4.5 out of 5, and it gives Coordinators nothing. Breaks the hard no | 
| B10 In-App Coordinator Training | 1 | 2 | CS | Training people on a broken 14.6-minute flow does not fix the flow. Breaks the hard no |

### Milestones

1. **Pilot, weeks 1–4:** Ship B1, B3 and B5 to 3 accounts. Run T1 in weeks 1–2.
2. **Pilot decision:** Go to general release if handoff completion reaches ≥65% and compliance time stays ≤7.0 min, with no rise in skipped checks.
3. **General release:** B6, B11 (if T1 confirms the gap), B9 and B2.
4. **Later:** Revisit B4 and B7 once B1 and B3 have proved the core flow.

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
