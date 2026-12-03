# GitHub Wrapped 2026 — Motion Video Storyboard v1

**Status:** DRAFT — held for Nik's approval. Nothing goes to VO or to Mr. Bigger until the script is locked.
**Format:** 9:16 vertical, 1080×1920, 30 fps · target runtime ~60 s (locks to the VO take)
**Style:** Infographic motion (HyperFrames), GitHub greens on near-black — same visual family as the Wrapped page
**Audio:** Narration by Instinct — peppy male voice (Nik's decision, Dec 3: he is not recording his own voice for this one) over a low music bed · burned-in captions + SRT file, same as the Deloitte film
**Data rule:** Every number on screen is from `stats.json` / `stats-summary.md` in this folder (GitHub pull, Dec 2, 2026, window Jan 1 – Dec 2). Count-up animations must resolve to the exact verified values. The heatmap renders from the real per-day data — no decorative squares.

## Narration script (locked wording once approved — ~135 words)

1. "January 2026. One contribution."
2. "By December the second: ten thousand, seven hundred and four. The year before? Seven. All of it."
3. "February: two hundred seventy-one. March: four eighty-six. September: one thousand, seven hundred forty-nine. It never flatlined again."
4. "Eighty-eight days in a row. And the streak is still running."
5. "Two hundred eighty-five days out of three hundred thirty-seven. The busiest one: three hundred sixty-four contributions. In a single day."
6. "Seven thousand, five hundred eighty-three commits under my own name. A hundred fifteen pull requests. Twenty new repos. And thousands more commits written by agents I built — to build with me."
7. "Every square is a day." *(then narration rests — the heatmap carries the scene)*
8. "January: one. December: a streak still running."

## Scenes

| # | Time | Visual | On-screen text | Narration |
|---|---|---|---|---|
| 1 | 0:00–0:05 | Black. A single green square fades in, alone, centre-low. Long hold. | JANUARY 2026 · **1** | Line 1 |
| 2 | 0:05–0:13 | The square multiplies into a field; counter rolls up and lands hard on the total. Small line beneath. | **10,704** contributions · All of 2025: 7 | Line 2 |
| 3 | 0:13–0:23 | Monthly bars grow left→right in GitHub greens, values on each bar; September's bar overshoots the frame top before settling. | 271 · 486 · 736 · 1,102 · 1,106 · 1,127 · 1,064 · **1,749** · 1,611 · 1,420 | Line 3 |
| 4 | 0:23–0:31 | A calendar strip lights day after day in sequence (Sep 6 → Dec 2), then the whole strip pulses once. | **88 days** · Sep 6 → Dec 2 · STILL RUNNING | Line 4 |
| 5 | 0:31–0:38 | A 337-cell grid fills to 285; one cell flares brighter than the rest and zooms. | **285 / 337 days** · Busiest day: Nov 6 — **364** | Line 5 |
| 6 | 0:38–0:48 | Leaderboard rows slide in with count-ups; second beat: three stat chips (7,583 / 115 / 20). | RyFine 906 · portfolio-website 853 · LTB Buddy 718 · kin-ubuntu 456 · BLOGS 433 | Line 6 |
| 7 | 0:48–0:56 | THE HEATMAP. Full-year grid populates square by square in date order from the real per-day data — the empty January edge, then ignition, then the wall of green. Camera slowly pushes in. | *(no text until the last beat)* 10,704 | Line 7 at scene head, then silence |
| 8 | 0:56–1:03 | Heatmap dims to background. Closing line types on; small credit line under. Hold to black. | **January: 1. December: a streak still running.** · nickhilster · GitHub Wrapped 2026 | Line 8 |

## Editorial calls in this draft (Nik can reverse any)

- **Leaderboard omits `noah-instinct-review`** (791 authored commits, #3 by count) — it's an internal working-repo name, not a product; the scene shows the product/public repos instead. One-line change to restore it.
- **Scene 7 narration is one line, then rest.** The heatmap is the money shot; talking over it would cheapen it.
- **No languages scene.** The 11th card (languages by bytes) is the weakest beat for video; cut for pace. Available if wanted.

## Decisions

- **Voice: LOCKED (Dec 3)** — Instinct, peppy male voice. Nik is not recording his own voice. VO brief: `instinct-vo-prompt.md` in this folder.
- **Music bed:** instrumental, low under VO. Settled at build stage.

## Production notes (for the build stage, after lock)

- Build on the staging machine, local drive only; Drive is for milestone pushes, never the working surface.
- Deliverables: MP4 (1080×1920, H.264 + AAC), SRT sidecar, frame-review sheet.
- QC (Muse, firsthand, same as the film): probe specs; captions verbatim vs locked script; every count-up's final frame equals the verified value; heatmap cell sum = 10,704; VO stem untouched in the render.
