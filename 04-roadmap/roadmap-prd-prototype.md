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
| A1 | Spotlight Curated Rail | 5 | 2 | Quick Win | 70 Core | Now | A hand-picked rail removes the 20-minute scroll for Wanderers and bypasses the distrusted algorithm; it reuses the existing rail component. |
| A4a | Mood-Based Entry Point (v1: 4 moods filter the rail) | 4 | 3 | Major Project | 70 Core | Now | Gives a Wanderer who cannot choose a one-tap starting point; Value is 4, not 5, because the mood effect on Month-1 retention is unproven. |
| A4 | Mood-Based Entry Point (full: login prompt, more moods, home-wide) | 4 | 4 | Major Project | 70 Core | Next | Extends v1 once it shows Wanderers use moods; needs a login-flow change and wider editorial tagging. |
| A5 | Personalized Spotlight Queue | 4 | 4 | Major Project | 70 Core | Next | Targets repetitive "because you watched" rows, but Wanderers have thin taste profiles and distrust the algorithm, so Value is 4, not 5. |
| A6 | Spotlight Digest Email | 4 | 2 | Quick Win | 20 Adjacent | Next | A new channel that reaches a 1.1-sessions-a-week Wanderer between visits; cheap if the first version reuses the A1 curated picks. |
| A2 | "Why You'll Love This" Label | 3 | 2 | Fill-In | 70 Core | Later | Helps decision paralysis, but hover is weak on TV where the pain is felt and it does not fix the empty-home problem; a distraction this quarter. |
| A3 | Hidden Gem Badge | 3 | 1 | Fill-In | 70 Core | Later | Cheap and echoes the "hidden gem" ask, but a badge alone does not shorten the 20-minute scroll. |
| A7 | Curator Profiles | 4 | 4 | Major Project | 10 Explore | Later | Answers the preference for human curators, but it is an unproven bet and only worth building once A1 proves curation moves Wanderers. |
| A9 | Advanced Filter Engine | 2 | 2 | Fill-In | 70 Core | Later | Wanderers want to be told what to watch, not to build filters; it mostly serves engaged users, not the Month-1 metric. |
| A8 | Watch Party (Spotlight) | 2 | 5 | Time Sinker | 10 Explore | Cut | Highest effort in the backlog with no link to a solo Wanderer's choice problem or Month-1 retention. |
| A10 | Offline Download | 1 | 4 | Time Sinker | 20 Adjacent | Cut | Does not touch the moment of misery (finding something to watch) and carries licensing and storage cost. |

### Now

Capacity: one major project's first shippable version plus one quick win. Both move Wanderer Month-1 retention.

- **A1 Spotlight Curated Rail (Quick Win).** *Ships:* a hand-picked rail of 12 titles in the top home position on mobile and TV, with a one-line editor note per title and a weekly refresh. Wanderers get it in a 50/50 holdout test. *Done when:* the rail is live in the test, Wanderer Month-1 retention is tracked by cohort, and Power User sessions per week and playback start rate are on a dashboard. Target: end of week 1.
- **A4a Mood-Based Entry Point v1 (Major Project, first version).** *Ships:* four editor-tagged moods (for example "quiet night in") that filter the A1 rail; no login prompt, no personalization. *Done when:* tapping a mood re-sorts the rail, mood-tap and play-from-rail events are logged, and the guardrails show no drop. Target: end of week 3.

### Next

Next one to two cycles. Scoping is started for each.

- **A4 Mood-Based Entry Point (full).** Mood prompt at login, 8-10 moods, applied across the home page. Scope after A4a usage data is in.
- **A5 Personalized Spotlight Queue.** A "Your Spotlight" list seeded from curated picks and play history; first version is rules-based, no new model.
- **A6 Spotlight Digest Email (Quick Win).** Weekly email with 3 picks taken from the A1 rail; personalization added only if the email lifts return visits.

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

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
