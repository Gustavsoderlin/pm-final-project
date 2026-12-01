# Strategic Discovery Map

## RouteLogic Velocity — Strategic Discovery Map (Day 2)

**Interactive Map:** [Open RouteLogic Velocity Strategic Discovery Map](https://gustavsoderlin.github.io/pm-final-project/01-product-thinking/routelogic-strategic-map.html)

**Core Strategic Bet:** Strip legacy noise from daily frontline work and restore offline and live-sync trust to protect enterprise renewals.  
*Grounded in 12 user interviews (`UXR-01`–`UXR-12`) and 10 bug reports (`BUG-2031`–`BUG-2090`).*

### Field Reality & Renewal Stakes
- **Users & Jobs (Who Hurts vs. Who Buys):**
  - *Delivery drivers (primary, 40+ stops):* Finish routes and prove delivery one-handed (`UXR-01`, `UXR-03`, `UXR-11`, `UXR-12`).
  - *Fleet dispatchers (3PL & night shift):* Reroute drivers live and trust one shared status board (`UXR-02`, `UXR-09`).
  - *Ops & regional managers (buyers):* Renew for enterprise admin reporting — only if frontline adoption holds (`UXR-04`, `UXR-10`).
- **Operational Crisis & Shadow Workarounds (Status Quo Winning):**
  - *WhatsApp is "the real system":* 8–15 min reassignment lag (`BUG-2044`) and 20–60 min status board lag (`BUG-2072`, `UXR-02`, `UXR-09`).
  - *5 of 7 drivers carry paper manifests:* Android 12/13 crashes past 40 stops (`BUG-2031`) and blank offline stop lists (`BUG-2050`, `UXR-03`, `UXR-06`, `UXR-12`).
  - *3 screens in the rain, only ~5% used:* `Start Route` and `Mark Delivered` buried (`BUG-2055`, `BUG-2079`) plus ~35% silent POD photo failures (`BUG-2061`, `UXR-01`, `UXR-04`, `UXR-07`, `UXR-11`).
- **Renewal Stakes:**
  - *Churn trigger:* Flagship enterprise account already evaluating a leaner competitor due to daily driver friction (`UXR-04`, `UXR-10`).
  - *Defensible moat:* Pair 1-tap frontline speed with the enterprise admin reporting depth buyers already rely on.

### Strategic Bets & Deliberate Cuts
- **Now — Frontline Speed (Cut 95% UI Clutter):**
  - Pinned driver home surfacing the ~5% core (`Start Route`, daily stops), tucking admin menus by role (`BUG-2079`, `UXR-04`, `UXR-11`).
  - One-tap doorstep `Mark Delivered` designed for one-handed use in the rain (`BUG-2055`, `UXR-01`).
  - *Next:* Local road closure and loading-dock overrides (`BUG-2068`, `UXR-05`).
- **Now — Core Trust (Fix Reliability First):**
  - Offline stop cache and crash-safe route state past 40 stops (`BUG-2031`, `BUG-2050`, `UXR-03`, `UXR-06`, `UXR-12`).
  - Instant push reroutes and real-time dispatcher board sync (`BUG-2044`, `BUG-2072`, `UXR-02`, `UXR-09`).
  - Queued background POD photo upload with explicit confirmation (`BUG-2061`, `UXR-07`).
- **Deliberate Cuts (What We Refuse):**
  - Freeze new admin buttons and niche feature requests until core frontline speed wins (`UXR-11`, `UXR-12`).
  - Defer low-priority urban GPS drift (`BUG-2085`) and onboarding tutorial rework (`BUG-2090`) — simplify the UI so drivers don't need a tutorial first.

### 3 Strategic Tensions
1. **Doorstep speed vs. reporting data depth:** Every compliance or audit field Ops wants adds taps in the rain, while stripping driver inputs risks starving the enterprise reports buyers renew for (`UXR-01`, `UXR-04` vs. `UXR-10`). *Resolution:* Auto-capture essential signals (GPS, timestamp, queued POD) and move non-critical reporting inputs off the doorstep path.
2. **Invisible plumbing vs. visible renewal relief:** Offline caching and real-time sync don't demo well to executives, yet shipping a redesigned UI on broken sync leaves WhatsApp and paper winning (`BUG-2031`, `BUG-2044` vs. `UXR-04`, `UXR-10`). *Resolution:* Ship reliability fixes and the 1-tap driver home as one paired milestone so buyers see immediate frontline adoption.
3. **One-tap speed vs. audit proof:** Instant delivery confirmation conflicts with photo POD verification when ~35% of uploads fail silently (`BUG-2055` vs. `BUG-2061`, `UXR-07`). *Resolution:* Decouple tap from network — confirm locally in one tap while retrying POD uploads reliably in the background with clear queue status.

---

## Module 1 — Baseline vs. Strategic Map Exercise (Water-Tracking App)

**Interactive Map:** [Open V1 vs. V3 Mindmap](https://gustavsoderlin.github.io/pm-final-project/01-product-thinking/strategic-map-v1-vs-v3.html)

### Responses
- **Write one feature from the map that, if an engineer asked “why is this a priority for our 12-week roadmap?”, you honestly could not give a strategic answer for.:** Virtual pet/plant gamification (and Instagram intake sharing). It sounds fun in a generic brainstorm, but if an engineer asked why we are spending weeks of a 12-week roadmap on it, there is no customer evidence, no retention link, and no business goal behind it—just AI-generated feature-factory noise.
- **Write one feature that looks “correct” for the app but has zero strategic weight, you have no idea if it helps the company make money or whether a single user actually asked for it.:** Personalized daily water intake calculator (based on weight, activity, and local weather). It looks completely standard and well-organized under 'Features', yet we have no evidence that users fail to hydrate because they don't know their exact ml target (rather than simply forgetting), nor any proof it drives retention or revenue. Organization is not strategy.
- **Compare V3 to your Step 1 baseline. What changed, and is the output objectively better, did the AI get smarter, or did your added PM knowledge (JTBD, effort/impact, retention) force it to be useful?:** V1 was an unprioritized wish list with no user or constraints; V3 became a decision-making framework with a specific target user (busy adults 25-40 who forget), concrete behavioral friction, effort-vs-impact cuts, monetization tradeoffs, retention risks, and real strategic tensions (such as invisible 1-tap UX vs. subscription willingness to pay). The AI did not get smarter—adding PM knowledge (JTBD, friction, effort/impact, monetization, retention) constrained it so it stopped listing everything possible and started surfacing tradeoffs worth debating.
- **Key takeaway: how does this prove the PM’s role is to think while the AI’s role is to execute?:** AI scales generation and structure, not judgment. Without a PM defining the target user, business constraints, and strategic lens, AI only accelerates building a feature factory; the PM's job is to frame the right problem, weigh tradeoffs, and decide what NOT to build.
