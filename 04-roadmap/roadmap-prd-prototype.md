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

### HEADER

**Title:** A2 · "Why You'll Love This" Label · **Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype

### 1. THE BIG PICTURE

**Vision:** Every Spotlight tile tells the Overwhelmed Casual Viewer, in one honest line drawn from their own history, why that title fits them, so they can pick and press play within 2 minutes of landing.

**Press Release:**

> *StreamLine ends the homepage scroll.* Overwhelmed casual viewers open StreamLine wanting to watch something good tonight, then lose minutes to Homepage Decision Paralysis: rows of posters with nothing to say about why any of them fits. Starting with a 10% pilot, every Spotlight tile now carries a one-line "Why You'll Love This" reason, such as "Because you finished *Night Harbor* and like slow-burn thrillers". It appears on hover or focus on web and TV, and on long-press on mobile, right where the decision happens.
>
> Each reason comes only from what the viewer has actually finished and the tastes they've shown. When StreamLine isn't confident, it shows the editor's blurb instead of guessing. No setup, no quiz, no extra screen: the reason shows up on the tile and the viewer presses play.

**Success Metrics:**

| Metric | Type | Target |
|---|---|---|
| Spotlight Play-Start Conversion Rate (play-start on a Spotlight title ≤2 min after homepage landing) | Primary | A statistically significant lift for the pilot arm vs. the generic Spotlight rail in the 10% cohort. Reason coverage ≥95% of Spotlight tiles by the end of week 4. |
| Overall Platform Watch-Time & Title Completion Rate | Guardrail | No statistically significant drop in the pilot arm vs. control. A drop means the labels are driving clicks without real fit. |

### 2. THE DETAILS

**User Stories**

1. **As an** Overwhelmed Casual Viewer, **I want** to see why a Spotlight title fits me while I'm looking at it **so that** I can decide without opening detail pages or leaving to search elsewhere.
   - *AC:* On hover or focus (web/TV) or a ≥500 ms long-press (mobile), the tile shows a reason of ≤90 characters within 200 ms, without navigating away from the homepage.
2. **As an** Overwhelmed Casual Viewer, **I want** the reason to name something I actually watched **so that** I can trust it rather than tune it out as marketing.
   - *AC:* A personal reason only names a title in the viewer's *finished* history and a taste trait shared with the Spotlight title. Otherwise the tile shows the editorial blurb, marked "Editor's pick".
3. **As the** Spotlight PM, **I want** label views and the play-starts that follow them logged per tile **so that** I can read Play-Start Conversion (≤2 min) for the pilot vs. control and check reason coverage.
   - *AC:* Each reveal fires `label_view` once per tile per session. Each play fires `play_start` with the seconds since homepage landing and the reason type (personal or editorial).

**Screens to Build** (exactly 3)

| # | Screen | UI elements |
|---|---|---|
| 1 | **Entry point: Homepage with Spotlight rail** | Header with theme toggle · "Spotlight" rail of 8 poster tiles (title, genre) · landing timer (time since homepage load) · demo toggle "New viewer (no history)" |
| 2 | **Feature core: revealed label on tile** | Tile in its revealed state · badge, either "Picked for you" (personal) or "Editor's pick" (fallback) · one-line reason (≤90 chars) · **Play** button · hint text for hover/focus and long-press |
| 3 | **Success: Now playing confirmation** | Title now playing · the reason that drove the pick · time-to-play with a pass/fail check against the 2-min window · events logged (`label_view`, `play_start`) · "Back to homepage" |

**Functional Requirements** (from MUST HAVE)

1. Every Spotlight tile shows a label on reveal. Coverage is 100% of tiles in the prototype, with ≥95% personal-or-editorial coverage in production, so a tile never shows an empty label.
2. A personal reason appears only when confidence ≥ threshold. Confidence counts as high when the Spotlight title shares a genre and ≥1 trait with a finished title, or shares ≥2 traits.
3. A personal reason only names a title in the viewer's finished history and a trait that both titles share. A reason that fails this check is thrown away and replaced with the editorial blurb.
4. Reasons are ≤90 characters. Longer ones fall back to the editorial blurb, never get cut off.
5. Reveal triggers: hover or keyboard focus (web/TV) show the label immediately. A touch long-press of ≥500 ms (mobile) shows it without starting playback.
6. The label appears on the tile itself. Showing it never navigates away from the homepage.
7. `label_view` fires once per tile per session. `play_start` records seconds since landing and the reason type.

**Smart Behaviors**

| Situation | → Outcome (If / Then) |
|---|---|
| Viewer finished a title with the same genre and ≥1 shared trait | **Then** show "Because you finished *[title]* and like [trait] [genre]s", badged "Picked for you" |
| Viewer shares ≥2 traits but no genre | **Then** show "Because you finished *[title]* and like [trait] stories" |
| Only a genre match, or no match at all | **Then** fall back to the editorial blurb, badged "Editor's pick" |
| New viewer with no finished history | **Then** every tile shows the editorial blurb. Never invent a reason. |
| Generated reason is >90 chars or names a title not in finished history | **Then** throw it away and show the editorial blurb (hallucination guard) |
| Long-press on mobile | **Then** show the label and don't start playback. Only a tap on **Play** or the tile plays. |

**Technical Constraints** (what not to build)

- No external APIs or live LLM calls. Reasons come from a local rules template over mock history.
- No login or accounts. One hard-coded viewer profile plus a "new viewer" toggle.
- State lives in vanilla JS variables only (the same idea as `useState`: no store, no backend, no localStorage beyond the theme).
- A single self-contained HTML file with no CDN, fonts, or images.

### 3. THE LOGISTICS

**Features Out** (WON'T HAVE now)

- Personalized ranking or reordering of the rail (that's A5a, scoped separately)
- Mood picker (A4, Later)
- Viewing or editing the taste profile
- Reasons on non-Spotlight rails
- A "Why am I seeing this reason?" explainer page
- Multi-language or tone variants
- Reasons in the weekly email (A6, Next)

**Edge Cases**

- **New viewer or empty history:** every tile falls back to editorial. Coverage still counts, but it's flagged as editorial in the event log.
- **A finished title gets removed from the catalog:** a reason that names it fails the history check and falls back.
- **The viewer moves focus quickly across many tiles:** each tile logs `label_view` only once, so counts aren't inflated.
- **Long-press released early (<500 ms):** treated as a tap, so the title plays.
- **Safety / hallucination guard:** the reason generator may only fill a template with values from the viewer's finished list and the title's own tags. Any output that names an unknown title, contains invented attributes, or runs over 90 chars is rejected before it's shown. A confident-but-wrong reason does more harm than an editorial one because it erodes trust and puts completion at risk (the guardrail).

**Decision Log**

1. **Template reasons over a free-form LLM for the Now cycle.** A template can only say true things about the viewer's history, which protects the completion guardrail. Free-form generation can come back once the pilot proves the label lifts Play-Start Conversion.
2. **No ranking changes in A2.** Keeping the rail order the same as control isolates the label's effect on Play-Start Conversion, so A2's result isn't mixed up with A5a's personalization lift.

**Evals**

| Eval | Target |
|---|---|
| Reason accuracy: % of personal reasons whose named title is in finished history and whose trait is shared (audited sample) | **100%** (any failure blocks the pilot) |
| Time-on-task: seconds from homepage landing to `play_start` in moderated prototype tests with Overwhelmed Casual Viewers | **≤120 s for ≥80% of sessions** |
| Safety trigger: % of generated reasons rejected by the guard (unknown title, >90 chars) and swapped for the editorial fallback | **Logged on 100% of rejections.** A rejection rate >5% triggers a template review before week 4 |

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

**Prototype:** [`04-roadmap/prototype.html`](prototype.html), a single self-contained file. Open it in any browser.

It shows the A2 "Why You'll Love This" flow end to end. Hover, focus or long-press a Spotlight tile to see a history-grounded reason, or an "Editor's pick" fallback when confidence is low (try the "New viewer" toggle). Press Play to see time-to-play checked against the 2-minute window, along with the logged `label_view` and `play_start` events. It works in light and dark themes.
