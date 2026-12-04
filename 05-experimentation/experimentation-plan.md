# A/B Experiment Brief, StreamLine (B2C)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | Spotlight Curated Rail |
| Persona | Wanderers (casual subscribers) |
| Expected outcome | faster choosing from 12 hand-picked films, more watching, and longer subscriptions |
| Primary success metric | Wanderer Month-1 retention |
| Baseline rate | ~66% |
| Guardrail metric | Power User sessions per week (4.8×) |
| Guardrail boundary | No more than a 5% relative drop (below about 4.6×); playback start rate no more than 2 pts below control |
| Second guardrail | Rail load failures and fallback under 1% of sessions, with the rail loading in under 2 seconds |
| Minimum Detectable Effect | +5 pts |
| Sample size per arm | 1,550 |
| Traffic split | 50 / 50 |
| Test duration | 9 weeks |
| Significance threshold | p < 0.05 (95%) |

## Control vs. Variant
- **Control (A):** StreamLine home without Spotlight: the existing home, unchanged, with no curated rail and no mood chips. Wanderers see the repeated "because you watched" rows and trending-heavy rows over the 15,000-title library, and descriptive search fails. In M2, users scrolled about 20 minutes, found nothing, and fell back on a DVD. In M3, Wanderers watch 61% trending content at 1.1 sessions a week, only 11% of visitors reach a 30+ minute session, and Full-Library cohorts show 63-68% Month-1 retention.
- **Variant (B):** The same home with Spotlight added (from the M4 PRD, with prototype-only screens removed):

Entry point: Home with Spotlight rail. App header with logo and theme toggle · "Tonight on Spotlight" heading · a 4-column grid of 12 cards on desktop, 1 column on mobile (poster, title, year, editor note, "Play now" cue), with the editorial #1 marked "Top pick tonight".

Functional requirements:
1. The Spotlight rail is the first content block on home, and on desktop all 12 cards are visible at 1440 × 900 px without scrolling, and on mobile the first card is fully visible at 375 × 667 px.
2. The rail contains exactly 12 cards, and 100% of them show poster, title and a one-line editor note of 120 characters or fewer.
3. Rail order is fixed editorial order. No ranking logic and no "because you watched" label are used.
4. One tap on any card starts playback (home to playing in 1 tap), and duplicate taps while playback starts are ignored.
5. Each Wanderer is assigned once to a 50/50 holdout flag (spotlight_enabled); holdout users see the existing home unchanged.
6. A play_start event is logged with the holdout flag and device, so Wanderer Month-1 retention and the playback start rate guardrail can be read per group and per device.
7. Existing home rows stay unchanged below the rail, in the same order, so the Power User experience (sessions per week, 4.8×) is only pushed down one block.
- **Held constant (isolation check):** - The only difference between arms is the Spotlight rail at the top of home. Control sees the existing home, and Variant sees the same home with the rail added above it.
- Existing home rows, in the same order, and the recommendation engine, including the "because you watched" logic.
- Search (BUG-1080), My List (BUG-1058) and trailer autoplay (BUG-1077).
- Onboarding, login, notifications and email. No digest email, no mood chips or login mood prompt, and no personalization.
- App version and release timing: one release for both arms, with the flag as the only difference.
- Kids profiles are excluded from both arms.
- Titles, pricing and promotions are the same, and no marketing runs against only one arm.
- Wanderers are assigned once and stay in their arm for the whole test. "Wanderer" is defined from pre-period behavior (sessions per week and trending share) and fixed at enrollment.
- The 12 editor picks are fixed for the full test. No weekly refresh.
- Power Users are randomized 50/50 in a separate stratum, for the guardrail only.
- Known bundled element: one-tap play is part of the treatment. If control's path goes through a detail page, that is a second difference, and it is noted here.

## Hypothesis
> I believe that Spotlight Curated Rail for Wanderers (casual subscribers) will result in faster choosing from 12 hand-picked films, more watching, and longer subscriptions, as measured by a +5 pts change in Wanderer Month-1 retention within 9 weeks. We will protect Power User sessions per week (4.8×) throughout the test.

## Shipping criteria
> We will **ship** if Wanderer Month-1 retention improves by ≥ +5 pts at p < 0.05 (95%) and Power User sessions per week (4.8×) does not reach No more than a 5% relative drop (below about 4.6×); playback start rate no more than 2 pts below control after 9 weeks.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 9 weeks, no results reviewed before this date.
