# Individual Insights: Development Process

> **Module 6 · Launch Impactful GTM Plans, ★ Deliverable 6 (Reflection)**
>
> _Personal reflection by Gustav Söderlin closing the RouteLogic Velocity final project._

## Friction points

- **Resisting the pull to build everything stakeholders asked for:** Early on, the hardest strategic discipline wasn't generating ideas — it was saying **"no"** cleanly. Sales wanted a new Manager Analytics view (`B8`), Customer Success wanted in-app training (`B10`), and frontline interviews surfaced 10 separate bugs and driver frustrations at once. Working through the Value vs. Effort matrix and setting an explicit **pilot Hard No** forced every decision back to one measurable bottleneck instead of shipping another layer of clutter.
- **Catching hidden operational edge cases only when prototyping:** Writing the PRD made the Shift Handoff Wizard look straightforward on paper, yet turning it into a clickable 3-screen prototype exposed real compliance and trust risks — such as coordinators trying to verbally mark unverified holds "resolved" or trusting stale sync data (`>15 min` old). Iterating the prototype against UX and product critique turned those edge cases into concrete product rules (**Audit Guard** and **stale-sync pause**).

## Aha! moment

- **When the Module 3 data flipped the problem we thought we were solving:** After Modules 1 and 2, it was easy to assume the entire frontline app was broken and start redesigning the Dispatch Board from scratch. Looking at the role-level telemetry and CSAT heatmap changed everything: **Core Dispatch was actually green (`4.1–4.3 / 5.0` CSAT, `91%` Coordinator DAU)**. The real cliff happened *after* route assignment — where `69%` of coordinators abandoned the flow during `14.6`-minute Compliance Checks and `11.3`-minute Shift Handoffs. Seeing how quickly surface complaints can send a team to fix the wrong screen — and how a single funnel breakdown re-centered the entire roadmap, experiment, and Tier M launch — was the defining turning point of the course.

## Key learnings

- **Focus relentlessly on outcomes, not outputs:** Shipping more features was literally what broke RouteLogic in the first place (`4 of 5` churning accounts cited complexity). Continuously anchoring every roadmap item, PRD requirement, and launch channel to a measurable behavior change (`31% → ≥65%` in-app Shift Handoff completion, `31 → ≤15 min/day` in workarounds) is the discipline we have to remind ourselves of every single sprint.
- **Be data-driven and look past the first comment and expressed pain point:** What users say first in an interview ("make it faster", "add training", "give me another dashboard") is a symptom, not a specification. Pairing qualitative field quotes with funnel completion, time-on-task benchmarks, and guardrail metrics (`≥99.5%` audit integrity, `≥4.3` Manager CSAT) exposes the actual root cause — and prevents "solving" frontline pain in a way that breaks what enterprise buyers renew for.
- **Prototypes, experiments, and GTM belong in one continuous chain:** Treating the PRD, interactive prototype, depot-cluster A/B test (`164 shifts/arm`), and Tier M launch plan (`$0` paid media, focused on in-app triggers + CS enablement) as connected parts of one bet makes go/no-go decisions objective long before launch day.
