# PRD & Prototype Sprint (Module 4)

## Confirm Claude's read, then audit MoSCoW
- **My finalized Must-Haves (after overriding the AI):** A 12-title editor-picked rail at the top of home, visible without scrolling.
Each card shows poster, title and a one-line editor note. The picks are hand-chosen, not algorithmic.
One tap on a card starts playback.
A 50/50 Wanderer holdout flag and a play-start event, so I can read Month-1 retention and the playback guardrail.
- **What I demoted from Must → Should/Won't, and why:** Mood chips (Should): a Wanderer can still find a film from the rail without them, so they fail my kill test. They stay in the build as optional.
Diversity of picks (Should): it's an editorial rule for the 12 titles, not something the user interacts with.
Per-pick and impression logging (Should): I only need the holdout flag and play-start event to read the test. The extra logging is early data for A5.
Kept as Must: the editor note. I'd have demoted it for the smallest possible build, but it's what makes the rail credible to a persona that distrusts algorithms.
Won't: personalization, a login mood prompt, AI labels, curator profiles, email, search fixes, My List and trailer autoplay.
- **One thing my PRD makes explicit that a vague brief would have missed:** Editor notes are hand-written static text reviewed by an editor, and no AI writes them. A vague brief would say "show why each film is picked" and leave a model to invent claims about films. My PRD rules that out and drops any card with a missing or unreviewed note.

## Check the prototype before you ship
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** The PRD says one tap starts playback, but it also has a mood chip. In the prototype, using a chip makes it 2 taps (chip, then card), while my time-on-task eval says "60 seconds or less with 1 tap." The chip is optional, so the eval needs to say 1 tap without a chip and 2 with one. I updated the PRD eval to say 1 tap without a chip and 2 with one.
I also had to decide that tapping a card goes straight to "Now playing" with no detail page. That keeps the one-tap Must and is why the 3 screens are entry, playing and confirmation.
- **My prototype check: GitHub link to 04-roadmap/prototype.html, or a screenshot of the core flow after Download raw file:** https://github.com/hbriks/pm-final-project/blob/main/04-roadmap/prototype.html
