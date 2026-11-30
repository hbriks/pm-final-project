# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** The Wanderer is a casual StreamLine subscriber (41% of the base, 1.1 sessions a week, 61% trending content). They want a film worth watching tonight.
- **Primary success metric (M3), your leading indicator:** Wanderer Month-1 retention. My target is a lift of at least 5 points to scale.
- **Moment of misery (M2), the specific friction blocking the goal:** They scroll 20 minutes through 15,000 titles, find nothing and give up. Repetitive "because you watched" rows and descriptive search that fails make it worse.
- **Guardrail metric (M3), what must not drop or break:** Power User sessions per week (currently 4.8×), plus overall playback start rate.

## Scan the backlog & set a human baseline
- **My instinctive highest-impact picks before Claude (2 to 3 feature IDs + why they move my M3 metric):** Personalized Spotlight Queue and the Spotlight Digest Email. I think the personalized queue could proactively bring titles to the user's attention that they wouldn't otherwise find. And the digest email does proactive outreach to draw in users who may not be logging in. Both can increase retention.

## Override with your evidence
- **Where did you override Claude? (feature + old vs. new score or lane + why):** A1 Curated Rail: Value 5 → 4. The Spotlight retention gap is directional, not proven, because the cohorts weren't randomly assigned. It stays in Now because it's low effort and the holdout test will show whether it works.
A4a Mood Entry: kept at Value 4 and in Now, but I reframed it as optional chips instead of a login prompt. My M2 research has only one theme (UXR-09) supporting moods, so I added a kill threshold if few Wanderers tap a chip. It also became the first input for A5.
A6 Digest Email: moved to first in Next, ahead of A4 and A5.
- **Did Claude over-value a Sales/Eng request your M2 interviews don’t support?:** Not really. The backlog didn't say where requests came from, and Claude cut the two clearest non-research items (A8 Watch Party, A10 Offline). The closest case was the mood entry (A4a), which started at Value 4 on one research theme. I kept it in Now but marked demand as unproven.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes, the digest email (A6). My M3 data shows the Month 0→1 drop is the biggest leak and Wanderers log only 1.1 sessions a week. An off-app channel with deep links reaches people who've stopped opening the app, and the rail can't. I kept A6 in Next, not Now, to match the lab's rule of one major project plus one quick win. I'd move it up if email opt-in checks out.

## Check the roadmap before you ship
- **My Now lane: one major project + one quick win, and what each ships:** A1 Curated Rail (quick win): a rail of 12 hand-picked titles in the top home position on mobile and TV. It has editor notes, a weekly refresh, and a 50/50 holdout test for Wanderers. Target: end of week 1.
A4a Mood Entry v1 (major project, first version): four optional mood chips that filter the A1 rail, with no login prompt. It has a kill threshold if few Wanderers tap a chip. Target: end of week 3.
- **My 70 / 20 / 10 check: mix reported in the file matches what I intend to ship:** The Now lane is 100 / 0 / 0, because both items are Core and two slots can't hold a split. The whole roadmap is 78 / 11 / 11 across 9 kept items: 7 Core, 1 Adjacent (A6 email) and 1 Explore (A7 curator profiles). That matches what I intend to ship, though Adjacent is lighter than the 20% target.
- **What I cut, and the “no” I’m protecting the scope from:** A8 Watch Party: it has the highest effort in the backlog (Effort 5) and serves groups, not the solo Wanderer.
A10 Offline Download: it doesn't touch the moment of misery, which is finding something to watch, and it adds licensing and storage cost.
The "no" I'm protecting: features that don't move Wanderer Month-1 retention, so the 3-week sprint stays on the rail and the mood test.
- **My Later backlog: explore bets and requests I’m parking, and where each came from:** A7 Curator Profiles (explore bet): UXR-02, 04, 10 and 12, the preference for human curation.
A2 "Why You'll Love This" Label: UXR-01, 04 and 12, the choice-overload and "tell me what's good" themes.
A3 Hidden Gem Badge: UXR-02, the hidden-gem ask.
A9 Advanced Filter Engine: BUG-1080 and UXR-07, the failed descriptive search.
