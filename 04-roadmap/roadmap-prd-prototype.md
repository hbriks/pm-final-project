# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

**Anchors:** Persona = the Wanderer (41% of base, 1.1 sessions a week, 61% trending content). Primary metric = Wanderer Month-1 retention (scale at +5 pts). Guardrails = Power User sessions per week (4.8×) and overall playback start rate. Capacity = 2 engineers + 1 designer, one 3-week sprint.

Quadrant rule: Value 4-5 = high value; Effort 1-2 = low effort. Quick Win = high value / low effort; Major Project = high value / higher effort; Fill-In = lower value / low effort; Time Sinker = lower value / higher effort.

### Scoring

| ID | Feature | Value | Effort | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| A1 | Spotlight Curated Rail | 4 | 2 | Quick Win | 70 Core | Now | A 12-title rail removes the 20-minute scroll and bypasses the distrusted algorithm. Value is 4, not 5: the retention lift is directional, not proven, so it earns Now on low effort and high learning, with a holdout test attached. |
| A4a | Mood-Based Entry Point (v1: 4 optional mood chips filter the rail) | 4 | 3 | Major Project | 70 Core | Now | Gives a Wanderer who cannot choose a one-tap starting point, and each tap is an explicit preference signal for A5. Value is 4, not 5: demand for moods is unproven (one research theme, UXR-09), so v1 is a test of whether Wanderers tap at all. |
| A4 | Mood-Based Entry Point (full: login prompt, more moods, home-wide) | 4 | 4 | Major Project | 70 Core | Next | Extends v1 to lift Wanderer Month-1 retention further, but only once v1 shows Wanderers use moods; needs a login-flow change and wider editorial tagging. |
| A6 | Spotlight Digest Email | 4 | 2 | Quick Win | 20 Adjacent | Next | A new channel that targets Wanderer Month-1 retention by reaching Wanderers who are not opening the app (1.1 sessions a week), with deep links that skip the scroll; first in Next because it is cheap and reuses the A1 picks. Email opt-in and compliance are unchecked. |
| A5 | Personalized Spotlight Queue | 4 | 4 | Major Project | 70 Core | Next | Aims to lift Wanderer Month-1 retention by fixing repetitive "because you watched" rows, but Wanderers have thin taste profiles and distrust the algorithm, so Value is 4, not 5; it waits for A1 clicks and A4a mood taps as its first inputs. |
| A2 | "Why You'll Love This" Label | 3 | 2 | Fill-In | 70 Core | Later | Helps decision paralysis, but hover is weak on TV where the pain is felt and it does not fix the empty-home problem; a distraction this quarter. |
| A3 | Hidden Gem Badge | 3 | 1 | Fill-In | 70 Core | Later | Cheap and echoes the "hidden gem" ask, but a badge alone does not shorten the 20-minute scroll. |
| A7 | Curator Profiles | 4 | 4 | Major Project | 10 Explore | Later | Answers the preference for human curators, but it is an unproven bet and only worth building once A1 proves curation moves Wanderers. |
| A9 | Advanced Filter Engine | 2 | 2 | Fill-In | 70 Core | Later | Wanderers want to be told what to watch, not to build filters; it mostly serves engaged users, not the Month-1 metric. |
| A8 | Watch Party (Spotlight) | 2 | 5 | Time Sinker | 10 Explore | Cut | Highest effort in the backlog with no link to a solo Wanderer's choice problem or Month-1 retention. |
| A10 | Offline Download | 1 | 4 | Time Sinker | 20 Adjacent | Cut | Does not touch the moment of misery (finding something to watch) and carries licensing and storage cost. |

### Now

Capacity: one major project's first shippable version plus one quick win. Both move Wanderer Month-1 retention.

- **A1 Spotlight Curated Rail (Quick Win).** *Ships:* a hand-picked rail of 12 titles in the top home position on mobile and TV, with a one-line editor note per title and a weekly refresh. Wanderers get it in a 50/50 holdout test. Picks cover several themes and a mix of popular and obscure titles, not one critic's taste. *Done when:* the rail is live in the test, Wanderer Month-1 retention is tracked by cohort, click-through is logged per pick (early signal for A5), and Power User sessions per week and playback start rate are on a dashboard. Target: end of week 1.
- **A4a Mood-Based Entry Point v1 (Major Project, first version).** *Ships:* four optional, skippable editor-tagged mood chips (for example "quiet night in") that filter the A1 rail; no login prompt, no personalization. *Done when:* tapping a mood re-sorts the rail, mood-tap and play-from-rail events are logged, and the guardrails show no drop. Target: end of week 3. *Kill threshold:* if only a small share of Wanderer sessions tap a chip, drop it and do not build A4. Proposed starting point is under 10% of Wanderer sessions; confirm the number with the eng and design leads before shipping.

### Next

Next one to two cycles. Scoping is started for each.

- **A6 Spotlight Digest Email (Quick Win), first in Next.** Weekly email with 3 deep-linked picks taken from the A1 rail; personalization added only if the email lifts return visits. First check Wanderer email opt-in and compliance with eng. If an email tool already exists, a manual one-off send to a Wanderer sample could test the channel before any build.
- **A4 Mood-Based Entry Point (full).** Mood prompt at login, 8-10 moods, applied across the home page. Only scoped if A4a clears its kill threshold.
- **A5 Personalized Spotlight Queue.** A "Your Spotlight" list whose first inputs are A4a mood taps and A1 click-through, plus play history; first version is rules-based, no new model.

### Later

Outcomes only; the source of each request is named. Later is the biggest lane.

- **A2 "Why You'll Love This" Label:** A Wanderer understands why a film fits in one line. *Source:* choice-overload and "tell me what is good" themes (UXR-01, 04, 12).
- **A3 Hidden Gem Badge:** Wanderers notice quality titles that are not trending. *Source:* the hidden-gem ask behind the repetitive-recommendations complaint (UXR-02).
- **A7 Curator Profiles (10% explore bet):** Wanderers follow a curator whose taste they trust. *Source:* preference for human curation (UXR-02, 04, 10, 12).
- **A9 Advanced Filter Engine:** A user narrows the library by decade, language or runtime. *Source:* failed descriptive search (BUG-1080, UXR-07).

### Cut List

| ID | Feature | Reason |
|---|---|---|
| A8 | Watch Party (Spotlight) | Effort 5 (real-time sync and chat) for a feature aimed at groups, not the solo Wanderer; no evidence it affects Month-1 retention. |
| A10 | Offline Download | Value 1: it does not address finding something worth watching, and it adds licensing and storage cost. |

### Now lane mix (70 / 20 / 10)

- **Now lane (2 items):** 100 / 0 / 0. A1 and A4a are both 70 Core. With 2 engineers and 1 designer, the lane only fits two items, so it cannot hold a 70/20/10 split.
- **Whole roadmap (9 kept items):** 78 / 11 / 11 (7 Core, 1 Adjacent in A6, 1 Explore in A7). That is close to 70 / 20 / 10, with Adjacent lighter than the target.
- **Watch:** the strongest Value scores assume Wanderer pain that was inferred from content-mix data, not interviews. The M3 data was also mobile-only, while this persona's pain is mostly on TV, so check the A1 test results by device.

## PRD snippets

**Title:** Spotlight Curated Rail with Mood Chips (roadmap items A1 + A4a) · **Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype

### 1. The Big Picture

**Vision:** Replace the Wanderer's 20-minute scroll with 12 hand-picked, explained films they can start in one tap.

**Press Release:**
Tonight, StreamLine opens on a short list instead of a library. Spotlight puts 12 films chosen by people, not an algorithm, at the very top of the home screen, each with a one-line reason it is worth your evening. There is nothing to scroll past and nothing to decide between 15,000 titles: pick one, tap it, and it plays.

For casual subscribers who watch about once a week and usually settle for whatever is trending, Spotlight turns "I could not find anything" into "that looked good." An optional mood chip, such as "Have a good cry," re-sorts the picks if you want to narrow them, and you can ignore it completely. Our target is a Month-1 retention lift for Wanderers, in a first month where about a third of Full-Library subscribers currently leave.

**Success Metrics:**
- **Primary:** Wanderer Month-1 retention. Scale at +5 pts vs. the 50/50 holdout; the working hypothesis is +10 pts over an 8-week window (two monthly cohorts).
- **Guardrail:** Power User sessions per week stays at 4.8×, and overall playback start rate does not drop.

### 2. The Details

**User Stories**

1. *As a Wanderer opening StreamLine tonight, I want to see a short set of hand-picked films at the top of home so that I can choose without scrolling through 15,000 titles.*
   - AC: the rail is the first content block, and all 12 cards are visible without scrolling at 1440 × 900 px on desktop, and the first card is fully visible at 375 × 667 px on mobile.
   - AC: the rail has exactly 12 cards, in a fixed editorial order.
   - AC: one tap on a card starts playback.
2. *As a Wanderer who distrusts "because you watched" rows, I want a one-line human reason on each pick so that I can trust a pick quickly.*
   - AC: all 12 cards show poster, title and an editor note of 120 characters or fewer.
   - AC: no card uses algorithmic wording ("because you watched", "recommended for you").
3. *(Should) As a Wanderer unsure what I want, I want to optionally tap a mood so that the picks re-sort to match.*
   - AC: four mood chips plus "All" appear above the rail; the user can ignore them and still play any card.
   - AC: tapping a chip moves matching films to the front without leaving the screen; tapping it again resets to editorial order.

**Screens to Build (exactly 3)**

1. **Entry point: Home with Spotlight rail.** App header with logo and theme toggle · "Tonight on Spotlight" heading · mood chip row (All, Have a good cry, Laugh out loud, Edge of my seat, Feel-good) · a 4-column grid of 12 cards on desktop, 1 column on mobile (poster, title, year, mood tags, editor note, "Play now" cue), with the editorial #1 marked "Top pick tonight" · a dimmed "existing home rows, unchanged" block below the rail.
2. **Feature core: Now playing.** Tapping a card goes straight here: poster as the player, title, the editor note, a progress bar showing playback started, time-to-play shown on screen, and "End test and show results" and "Back to Spotlight" buttons.
3. **Success / confirmation: Prototype results.** A test-harness summary (a real viewer would not see this screen): film picked, seconds from open to play, taps used, mood chip used (if any) · the logged events (`play_start` with the holdout flag, `mood_tap` if used) · "Try again" button.

**Functional Requirements** (all from Must Have)

1. The Spotlight rail is the first content block on home, and on desktop all 12 cards are visible at 1440 × 900 px without scrolling, and on mobile the first card is fully visible at 375 × 667 px.
2. The rail contains exactly 12 cards, and 100% of them show poster, title and a one-line editor note of 120 characters or fewer.
3. Rail order is fixed editorial order. No ranking logic and no "because you watched" label are used.
4. One tap on any card starts playback (home to playing in 1 tap), and duplicate taps while playback starts are ignored.
5. Each Wanderer is assigned once to a 50/50 holdout flag (`spotlight_enabled`); holdout users see the existing home unchanged.
6. A `play_start` event is logged with the holdout flag, so Wanderer Month-1 retention and the playback start rate guardrail can be read per group.
7. Existing home rows stay unchanged below the rail, in the same order, so the Power User experience (sessions per week, 4.8×) is only pushed down one block.

**Smart Behaviors**

| Situation | Outcome |
|---|---|
| Wanderer is assigned to Spotlight and opens home | Rail is first, "All" is selected, cards are in editorial order. |
| Wanderer is in the holdout | Existing home is shown unchanged; only the holdout flag is logged. |
| Wanderer taps a mood chip | Matching films move to the front, the other films follow, still 12 cards; chip is highlighted; `mood_tap` is logged. |
| Wanderer taps the active chip again, or "All" | Rail returns to editorial order. |
| Wanderer taps a card | Playback starts at once with no confirmation modal; `play_start` is logged. |
| Wanderer ignores the chips | Nothing blocks or nags; any card still plays in one tap. |
| Wanderer taps twice quickly | Second tap is ignored (one `play_start` per pick). |
| A title is no longer available, or its editor note is blank or unreviewed | Card is dropped and the next editorial pick fills the slot; never shown blank. |
| Fewer than 8 valid picks remain | The whole rail is hidden and the existing home is shown. |
| Poster image fails to load | A text-only card with the title is shown and stays tappable. |

**Technical Constraints (what not to build)**
- No external APIs, no real video, and no algorithmic or ML ranking.
- No login, no accounts and no stored profile; state lives in memory only (`useState`-style, no persistence).
- 12 hard-coded real films from 2016 or later with taste-based editor notes (no ratings, no external data, no real poster art) and CSS-drawn posters.
- No My List, search, trailer autoplay or personalization.

### 3. The Logistics

**Features Out** (from Won't Have, now)
- Personalized or algorithmic ranking (A5) · mood prompt at login or more than 4 moods (A4 full) · AI-generated "why you'll love this" labels (A2) · curator profiles or following (A7) · email digest (A6) · fixing descriptive search (BUG-1080) · add to My List from the rail (My List does not sync, BUG-1058) · trailer autoplay (BUG-1077).
- Could Have, next sprint: a "show me another" swap button and editor tooling for the weekly refresh.

**Edge Cases**
- *Unavailable title (license ends):* removed from the rail and backfilled, as above; never shown as playable.
- *Slow load:* if the rail data takes longer than 2 seconds, show the existing home instead of a blank space.
- *Kids profiles:* the rail is not shown, so adult picks never appear there.
- *TV remote:* the first card takes focus by default and left/right moves between cards. This matters because the persona's pain is mostly on TV while the M3 funnel data was mobile-only.
- *Safety / hallucination guard:* editor notes are hand-written static text reviewed by an editor before publishing. No LLM writes or edits a note, so a note cannot state a made-up fact about a film. A card with an unreviewed note is not shown.

**Decision Log**
1. **Mood chips are a Should, not a Must.** The rail alone lets a Wanderer reach a film tonight. The chips ship as optional and skippable, and are dropped (A4 full not built) if few Wanderer sessions tap them. The proposed threshold is under 10% of Wanderer sessions, to be confirmed with the eng and design leads before shipping.
2. **Hand-written notes instead of AI labels.** The note stays a Must because it is what makes the rail credible to a persona that distrusts algorithmic rows. AI-written "why you'll love this" labels (A2) are in Later because they risk wrong claims and look like the algorithm.

**Evals** (targets are proposals to confirm with eng and analytics)
1. **Time-on-task:** median time from app open to playback start of 60 seconds or less, in 1 tap without a mood chip or 2 with one, versus the 20-minute give-up case in UXR-01.
2. **Retention and guardrails:** Wanderer Month-1 retention at least +5 pts vs. holdout after 8 weeks (pivot between 0 and +5, kill at no lift), with Power User sessions per week holding at 4.8× and playback start rate not below the holdout.
3. **Safety / accuracy:** 100% of sessions show exactly 12 cards, and 0 cards show a blank, unreviewed or unavailable title.

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

Prototype: `04-roadmap/prototype.html`

It demonstrates the Wanderer's core flow: open home, see 12 hand-picked films with editor notes at the top, optionally tap a mood chip, and start a film in one tap, with time-to-play and the logged events shown on the confirmation screen.
