# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

**Initiative:** StreamLine Spotlight · **Persona:** The Overwhelmed Casual Viewer · **Moment of misery:** Homepage Decision Paralysis
**Primary metric:** Spotlight Play-Start Conversion Rate (play-start on a Spotlight title within 2 min of homepage landing) · **Guardrail:** Overall Platform Watch-Time & Title Completion Rate
**Team constraints (assumed):** 1 PM, 1 designer, 4 engineers, 1 data scientist · one 6-week cycle (3 × 2-week sprints) ending in a 10% pilot cohort.

Quadrant rule: Value 4–5 = high value; Effort 1–2 = low effort. Quick Win = high value / low effort · Major Project = high value / high effort · Fill-In = low value / low effort · Time Sinker = low value / high effort.

### Scoring

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| A2 | "Why You'll Love This" Label | 5 | 2 | Quick Win | 70 Core | Now | Answers "why does this fit me?" at the point of choice, the exact gap behind decision paralysis, so it should lift Play-Start Conversion fastest. |
| A5a | Personalized Spotlight Queue v1 (pilot) | 5 | 3 | Major Project | 70 Core | Now | First shippable slice of A5: a taste-ranked "Your Spotlight" rail for the pilot cohort that proves personal relevance beats generic curation on play-start without hurting completion. |
| A5 | Personalized Spotlight Queue (full rollout) | 5 | 4 | Major Project | 70 Core | Next | Rolls A5a out to every market and device, with cold-start handling. Gated on the pilot lifting the primary metric while watch-time and completion hold. |
| A6 | Spotlight Digest Email | 4 | 2 | Quick Win | 20 Adjacent | Next | Adds a weekly re-engagement loop outside the app to drive 7-Day Spotlight Retention. It needs the A5 queue and A2 reasons to send good picks, so it follows them. |
| A4 | Mood-Based Entry Point | 4 | 3 | Major Project | 10 Explore | Later | Targets the "current mood" half of the misery, but a login mood picker is an unproven interaction that adds a step before the user can watch. |
| A1 | Spotlight Curated Rail | 3 | 2 | Fill-In | 70 Core | Later | A purely editorial rail is just another row unless it explains its picks; its editorial pool feeds A5a instead of shipping as a separate rail. |
| A3 | Hidden Gem Badge | 2 | 1 | Fill-In | 70 Core | Later | Low-viewcount titles risk early bounces (a guardrail risk) and a badge doesn't explain fit to the persona. |
| A9 | Advanced Filter Engine | 2 | 2 | Fill-In | 70 Core | Later | More filters mean more decisions, which is the opposite of what an overwhelmed casual viewer needs. Best suited to power users. |
| A7 | Curator Profiles | 3 | 3 | Time Sinker | 10 Explore | Cut | Following curators asks the casual viewer for ongoing effort and doesn't speed up a play-start within 2 minutes. |
| A10 | Offline Download | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Doesn't address homepage paralysis, and DRM/licensing work would use up the cycle. |
| A8 | Watch Party (Spotlight) | 2 | 5 | Time Sinker | 10 Explore | Cut | Synchronized group viewing is a different job for a different persona, and it's the highest-effort item. |

### Now

_This cycle (weeks 1–6). Sized to one squad: one major project (first shippable version) plus one quick win that moves the primary metric._

- **A5a · Personalized Spotlight Queue v1 (Major Project, 70 Core)**
  - **What ships:** A "Your Spotlight" homepage rail of 10 titles per user, ranked by taste-profile match from the editor-curated Spotlight pool and refreshed daily. It goes to a 10% pilot cohort as an A/B test against the generic Spotlight rail.
  - **Done when:** The pilot is live by the end of week 6, with Play-Start Conversion (≤2 min), title completion rate, and total watch-time instrumented per arm, and the experiment readout is scheduled.
- **A2 · "Why You'll Love This" Label (Quick Win, 70 Core)**
  - **What ships:** A one-line AI-generated reason ("Because you finished *X* and like slow-burn thrillers") on every Spotlight tile: on hover for web and TV, on long-press for mobile. It falls back to the editorial blurb when confidence is low.
  - **Done when:** Live in the pilot by the end of week 4, with reason coverage ≥95% of Spotlight tiles and label view → play-start tracked on the Spotlight dashboard.

### Next

_Cycles 2–3. Scoped, not committed._

- **A5 · Personalized Spotlight Queue (full rollout):** Roll out to all markets and devices with cold-start defaults for new users. Ships only if A5a lifts Play-Start Conversion and watch-time and completion stay flat.
- **A6 · Spotlight Digest Email (Quick Win, 20 Adjacent):** A weekly opt-in email with 3 picks from the user's A5 queue, each with its A2 reason and a deep link straight into playback. Measured on 7-Day Spotlight Retention.

### Later

_The 10% explore bets plus the rest of the backlog. Fill-Ins sit here: they would be distractions this quarter._

- **A4 · Mood-Based Entry Point (10 Explore):** Outcome: viewers can tell us their mood in one tap and get a Spotlight rail that fits it. Source: M2 UXR.
- **A1 · Spotlight Curated Rail (Fill-In):** Outcome: editors keep a trusted, hand-picked pool that feeds the personalized queue. Source: M2 UXR.
- **A3 · Hidden Gem Badge (Fill-In):** Outcome: high-quality, under-watched titles get discovered without hurting completion rate. Source: M3 Data.
- **A9 · Advanced Filter Engine (Fill-In):** Outcome: power users can narrow the catalog by decade, language, and runtime. Source: Engineering.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| A7 | Curator Profiles | Time Sinker: needs ongoing social effort from a viewer who wants a quick, low-effort pick, and doesn't move the primary metric. |
| A10 | Offline Download | Time Sinker: unrelated to homepage decision paralysis, and DRM/licensing work would use up the cycle. Sales request, revisit with the platform team. |
| A8 | Watch Party (Spotlight) | Time Sinker: a different job and persona (social viewing) at the highest effort on the backlog. Sales request, not this quarter. |

### Now lane mix (70 / 20 / 10)

**Now lane: 100 / 0 / 0** (2 of 2 items are 70 Core: A2, A5a).
Whole roadmap (Now + Next + Later): 6 Core / 1 Adjacent / 1 Explore ≈ 75 / 12.5 / 12.5. Now is deliberately all Core: the pilot has to prove Spotlight fixes decision paralysis before we spend on the Adjacent email channel (A6, Next) or the Explore mood bet (A4, Later). A4 scored Value 4, so it was eligible for the second Now slot, but A2 moves the primary metric with lower effort and risk.

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
