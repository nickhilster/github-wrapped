# GitHub Wrapped <YEAR> — Motion Video Storyboard

**Status:** DRAFT — held for the user's approval. Nothing goes to VO or build
until the script is locked.
**User:** <USERNAME> · **Window:** <YEAR>-01-01 → <PULL_DATE>
**Format:** 9:16 vertical, 1080×1920, 30 fps · target runtime ~60 s (locks to the VO take)
**Style:** Infographic motion, GitHub greens on near-black (`#0d1117` ground;
greens `#9be9a8 / #40c463 / #30a14e / #216e39`)
**Audio:** Narration of the locked script below · burned-in captions + SRT
**Data rule:** Every number on screen comes from `stats.json` /
`stats-summary.md` in this project (verified in Phase 1 of `WORKFLOW.md`).
Count-up animations must resolve to the exact verified values. The heatmap
renders from the real per-day data — no decorative squares.

## How to fill this in

Pull every `<PLACEHOLDER>` from `stats-summary.md`. Spell **every number in
the narration out in words** — voices (human and TTS) read digits
unreliably; spelled-out numbers are the biggest quality lever in the
production. If a beat's data doesn't exist for this user (e.g. no streak,
no prior-year contrast), adapt the beat and note the change under
*Editorial calls* — never invent a number to fill the shape.

## Narration script (locked wording once approved — ~135 words)

1. "<MONTH> <YEAR>. <FIRST_COUNT_IN_WORDS> contribution(s)."
2. "By <PULL_DATE_SPOKEN>: <TOTAL_IN_WORDS>. The year before? <PRIOR_YEAR_TOTAL_IN_WORDS>. All of it."
3. "<MONTH_2>: <VALUE_IN_WORDS>. <MONTH_3>: <VALUE_IN_WORDS>. <PEAK_MONTH>: <VALUE_IN_WORDS>. It never flatlined again."
4. "<STREAK_IN_WORDS> days in a row. And the streak is still running." *(if the streak has ended: "…days in a row." and adjust scene 4)*
5. "<ACTIVE_IN_WORDS> days out of <WINDOW_IN_WORDS>. The busiest one: <BUSIEST_IN_WORDS> contributions. In a single day."
6. "<AUTHORED_COMMITS_IN_WORDS> commits under my own name. <PRS_IN_WORDS> pull requests. <REPOS_CREATED_IN_WORDS> new repos. And thousands more commits written by agents I built — to build with me." *(final sentence: adapt to the user's story, keep it true)*
7. "Every square is a day." *(then narration rests — the heatmap carries the scene)*
8. "<MONTH_1>: <FIRST_COUNT>. <MONTH_NOW>: a streak still running." *(mirror line 1; adapt the ending if the streak ended)*

## Scenes

| # | Time* | Visual | On-screen text | Narration |
|---|---|---|---|---|
| 1 | 0:00–0:05 | Black. A single green square fades in, alone, centre-low. Long hold. | <MONTH> <YEAR> · **<FIRST_COUNT>** | Line 1 |
| 2 | 0:05–0:13 | The square multiplies into a field; counter rolls up and lands hard on the total. Small line beneath. | **<TOTAL>** contributions · All of <PRIOR_YEAR>: <PRIOR_TOTAL> | Line 2 |
| 3 | 0:13–0:23 | Monthly bars grow left→right in GitHub greens, values on each bar; the peak month's bar overshoots the frame top before settling. | <M1> · <M2> · … · **<PEAK>** · … (all months, from stats) | Line 3 |
| 4 | 0:23–0:31 | A calendar strip lights day after day in sequence (<STREAK_START> → <STREAK_END>), then the whole strip pulses once. | **<STREAK> days** · <START> → <END> · STILL RUNNING *(if true)* | Line 4 |
| 5 | 0:31–0:38 | A <WINDOW>-cell grid fills to <ACTIVE>; one cell flares brighter than the rest and zooms. | **<ACTIVE> / <WINDOW> days** · Busiest day: <BUSIEST_DATE> — **<BUSIEST_COUNT>** | Line 5 |
| 6 | 0:38–0:48 | Stat chips land first as spoken (<AUTHORED> / <PRS> / <REPOS>), then leaderboard rows slide in with count-ups. | <REPO_1> <N1> · <REPO_2> <N2> · <REPO_3> <N3> · <REPO_4> <N4> · <REPO_5> <N5> | Line 6 |
| 7 | 0:48–0:56 | THE HEATMAP. Full-year grid populates square by square in date order from the real per-day data. Camera slowly pushes in. | *(no text until the last beat)* <TOTAL> | Line 7 at scene head, then silence |
| 8 | 0:56–1:03 | Heatmap dims to background. Closing line types on; small credit line under. Hold to black. | **<MONTH_1>: <FIRST_COUNT>. <MONTH_NOW>: a streak still running.** · <USERNAME> · GitHub Wrapped <YEAR> | Line 8 |

*\*Times are storyboard estimates. Phase 4 replaces them with timings
measured from the actual VO recording — the recording wins.*

## Editorial calls in this draft (the user can reverse any)

- Leaderboard shows the top repos by **user-authored** commits. Any repo
  the user considers internal gets omitted here, by their call, and the
  omission is recorded: <LIST OR "none">.
- Scene 7 narration is one line, then rest. The heatmap is the money shot;
  talking over it would cheapen it.
- <ANY BEAT ADAPTED FOR MISSING DATA, OR "No adaptations — all beats had data.">

## Decisions

- **Voice:** <ROUTE + VOICE, locked with date> — see the VO commission in
  this project.
- **Music bed:** <none (default) / track + licence>.

## Production notes (for the build stage, after lock)

- Deliverables: MP4 (1080×1920, H.264 + AAC), SRT sidecar, frame-review sheet.
- QC (per `WORKFLOW.md` Phase 6): probe specs; captions verbatim vs locked
  script; every count-up's final frame equals the verified value; heatmap
  cell sum = <TOTAL>; VO stem untouched in the render (0 ms offset).
