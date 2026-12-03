# QC checklist — GitHub Wrapped

Run against the **final rendered file**, firsthand — not against the build's
own claims. Every box must pass; any failure means fix the cause, re-render,
and re-run the *whole* checklist (a re-render invalidates earlier checks).
Record the measured values in the build note, not just "OK".

## Data (before / alongside the render)

- [ ] `stats.json` per-day cells sum **exactly** to the reported total: <TOTAL>
- [ ] Monthly totals sum to the same total; active days = count of non-zero days
- [ ] Longest streak recomputed from per-day data matches the script
- [ ] The data file the *build* consumed re-sums to the same total (no hand-typed numbers in the build)

## Specs & decode

- [ ] ffprobe: 1080×1920 · 30 fps · H.264 video + AAC audio
- [ ] Duration within ±0.2 s of the timing map's runtime (VO + end hold)
- [ ] Full decode pass, zero errors; frame count = duration × 30

## Audio integrity

- [ ] Render audio extracted and cross-correlated vs the locked VO stem at ≥5 points across the runtime
- [ ] Best offset **0 ms at every point**; correlation ≈ 1.0 (≥ 0.999)
- [ ] VO never trimmed / stretched / shifted / re-levelled (the correlation check is the proof)

## Captions

- [ ] Every SRT cue's text is **verbatim** locked script (packed-text equality, not eyeball)
- [ ] Cue onsets match the timing map's measured word timings
- [ ] Burned-in captions are the same cues as the SRT

## Numbers on screen (pull the landing frames and read them)

- [ ] Total counter lands on **<TOTAL>** and holds
- [ ] Monthly bars land on the exact per-month values; peak month highlighted
- [ ] Streak strip fully lit: **<STREAK>** days, correct dates
- [ ] Day grid: **<ACTIVE> / <WINDOW>**, busiest-day cell flared at the right date with **<BUSIEST_COUNT>**
- [ ] Stat chips: **<AUTHORED_COMMITS>** · **<PRS>** · **<REPOS_CREATED>**
- [ ] Leaderboard rows equal the stats file's top repos by authored commits

## Heatmap

- [ ] Built from the real per-day data in the real GitHub layout (7 rows, correct Jan 1 weekday offset)
- [ ] Final heatmap frame's year-shape is true to the data (empty stretches where the data is empty)
- [ ] No decorative squares anywhere in the film

## Visual pass

- [ ] Frame-review sheet pulled (one frame per scene) and every frame eyeballed
- [ ] No caption collisions, no competing elements over the closing lines
- [ ] Contrast sane on the near-black ground; nothing carried by colour alone where text is required

## Sign-off

- [ ] Build note written: renderer + versions, build machine, tokens, data consumption, substitutions, deviations, and these measured QC values
- [ ] Deliverables in place (MP4 + SRT + frame-review sheet + build note); sizes/checksums verified after transfer
- [ ] **Nothing published anywhere** — delivery only, until the user says otherwise
