# GitHub Wrapped 2026 — v1 build note

Built 2026-12-03. Spotify Wrapped / YouTube Recap style, 9:16, built only from the verified `stats.json` / `stats-summary.md` and the locked Take 2 VO.

## Deliverables

- `renders/GitHubWrapped2026_v1.mp4` — 1080×1920, 30 fps, 1,767 frames, 58.90 s, H.264 + AAC (24 kHz mono), 5,502,494 bytes (final polish render; MD5 `2804ea60056a70d4929af908b9b776b4`)
- `renders/GitHubWrapped2026_v1.srt` — 26 cues, same cues as the burned-in captions
- `qc/frame-review-sheet.png` — one frame per scene (plus per-scene frames in the VM project `qc/frames/`)

## Renderer

- **Build machine: dell-nik** (`~/dev/github-wrapped-2026/`), using the pre-authorised fallback. Legion-win was tried first: the project folder is staged there and Node v26.13.1 is present, but npm only runs via the `cmd` shim (the PowerShell execution policy blocks `npm.ps1`) and — the hard blocker — **no Chrome/Chromium is installed and there is no Puppeteer cache**, which the HyperFrames headless render requires. Rather than stall on a ~150 MB browser install and an unproven Windows render path, the build ran on dell-nik's proven pipeline and the deliverables were copied into legion-win's project folder (`D:\DEV\github-wrapped-2026\renders\`, verified by MD5).
- HyperFrames **0.10.10** (`npx hyperframes@0.10.10 render`, `--quality looks`, 4 workers, headless Chrome `/usr/bin/google-chrome`), GSAP timeline (local `gsap.min.js`, same bundled copy as the Deloitte film), Inter (WOFF2, weights 400–900, Fontsource CDN) as the clean sans.
- VO mux: `ffmpeg`, locked WAV → AAC 128k only. No trim, no stretch, no shift, no re-level. WAV MD5 matched before and after transfer to dell-nik (`ea82ed9b47bd7d2a1576988c2b634086`).
- **No music bed** in this pass, per brief — the master is VO-only and clean.

## Palette & type

Near-black `#0d1117`; empty cell `#161b22`; contribution greens `#9be9a8 / #40c463 / #30a14e / #216e39` (brief-specified). Count→level thresholds (used identically in the streak strip, the 337-day grid, and the heatmap): 0 → empty · 1–9 → `#9be9a8` · 10–24 → `#40c463` · 25–59 → `#30a14e` · 60+ → `#216e39`.

## How the heatmap data was consumed

`build/data.js` is generated from `stats.json` → `calendar.per_day` ([date, count, weekday] × 337). Verified before animating: **cell sum = 10,704**, 285 active days, Nov 6 = 364, monthly sums match `stats-summary.md` exactly (Feb 271 · Mar 486 · Apr 736 · May 1,102 · Jun 1,106 · Jul 1,127 · Aug 1,064 · Sep 1,749 · Oct 1,611 · Nov 1,420). The heatmap uses the real GitHub layout — 7 rows (Sun–Sat) × 49 week columns, Jan 1 2026 falling on a Thursday (offset 4) — and cascades in date order, 50.60–52.90 s. The streak strip (S4) is the real per-day cells for Sep 6 → Dec 2 (indices 248–335; longest run recomputed from the data = 88, no zero days inside). The S5 grid is all 337 days in date order with the Nov 6 cell (index 309) flared.

## Deviations from the brief / storyboard

1. **Build machine** — dell-nik fallback, as above (brief pre-authorised).
2. **Scene 6 order** — the storyboard table shows leaderboard rows as the scene's text with the stat chips as a "second beat", but the VO speaks 7,583 / 115 / 20 first. The render follows the VO (per the brief's measured timing map): hero 7,583 at 39.12, chips at 43.00 / 44.62, leaderboard rows in under "agents I built" at 45.95–48.02. No numbers changed. Leaderboard is Nik-authored commits, omitting `noah-instinct-review` per the storyboard's editorial call: RyFine 906 · portfolio-website 853 · LTB Buddy 718 · kin-ubuntu 456 · BLOGS 433.
3. **Scene 7 duration** — the storyboard allowed ~8 s of narration rest over the heatmap; Take 2 leaves only a 0.72 s pause. Per the brief, the cascade runs fast (50.60–52.90) and the completed wall carries under the close as a dimmed, darkened background. The VO was not touched to manufacture a gap.
4. **Per-day range** — `stats.json` returns 337 days, 2026-01-01 → **2026-12-03** (Dec 3 = 0 contributions, rendered as an empty cell). That is what makes "285 of 337" exact against the returned calendar; the summary's stated window ends Dec 2.
5. **Polish re-render** — the first render had two caption collisions (S3 punch line vs. caption pill; S5 callout vs. caption pill) and a too-busy close (S7's total competing with the closing lines). Spacing was adjusted, the S7 total fades out as the close begins, and the film was re-rendered; the deliverable above is the second render.

## Verification (firsthand, on the final file)

- ffprobe: 1080×1920, 30/1 fps, H.264 + AAC 24 kHz mono, duration 58.900 s; frame count **1,767** (= 58.90 × 30); full decode pass, no errors.
- Audio integrity: render audio cross-correlated against the locked WAV at 2 / 12 / 25 / 40 / 50 / 55 s — **best offset 0.0 ms at every point, correlation 0.9994–1.0000** (AAC encode is the only transformation).
- Captions: `build/captions.py` asserts the 26 cues' packed text equals the locked storyboard script verbatim before generating `caption-cues.js` + the SRT — passed. (The ASR word file hears "at a 337"; a larger-model re-check during VO QC confirmed the take actually says "out of", and the captions follow the locked script.)
- Frames pulled and eyeballed for every scene: counter lands on **10,704** (9.3 s), bars land on the exact monthly values with September highlighted, **88** strip fully lit, **285/337** grid with the Nov 6 callout (**364**), **7,583** hero with **115 / 20** chips, leaderboard exact, heatmap wall complete with the empty January edge, close over the dimmed heatmap, fade to black at 58.25–58.90.

Nothing has been published or uploaded anywhere.
