# WORKFLOW.md — Produce a GitHub Wrapped video in one shot

**You are the executing agent.** This runbook takes you from "the user wants
their GitHub Wrapped" to a finished, QC-passed vertical motion video. Work the
phases in order. Every phase ends in a **verification gate**: do not start the
next phase until the gate passes. If a gate fails, fix the cause and re-check
— never route around a failed gate.

Inputs you need from the user (ask once, up front, if not already known):
GitHub username · the year to wrap · where deliverables should land.
Everything else, this workflow decides or derives.

---

## The hard rules (they outrank every phase instruction)

1. **Numbers come only from the verified stats file.** No number appears in
   the script, on screen, or in a caption unless it is in `stats.json` /
   `stats-summary.md` and passed the Phase 1 gate. Not from memory, not from
   the user's profile page, not from a previous run.
2. **The script locks.** The user approves the narration script in Phase 2.
   After that, nobody — including you — silently edits it. Wording problems
   found later are *proposed* to the user, never applied. Captions are
   generated from the locked script verbatim.
3. **The voice is never touched.** The locked narration recording is muxed
   into the render as-is: no trimming, no time-stretching, no shifting, no
   re-levelling. Scene timings adapt to the voice (Phase 4), never the
   reverse.
4. **Verify against primary artifacts, not reports.** If another agent or
   tool produced an intermediate (stats, a take, a render), check the artifact
   itself before building on it. An agent's claim about a file is not the
   file.
5. **Substitutions are announced, not smuggled.** Any capability fallback
   (Phase 0) is named to the user, with its quality delta, before building —
   and recorded in the build note.
6. **Nothing is published** — uploaded, posted, or shared — without the
   user's explicit word. Delivery to the user's chosen folder is the end of
   the line.

---

## Phase 0 — Capability check

**Goal:** Know exactly how *you* will execute each capability before touching
data, so there are no mid-production surprises.

**Steps:**

1. Inventory yourself against the five capabilities this production needs:
   - **GitHub data access** — authenticated API/`gh` access to the user's
     account, or a fallback route.
   - **Voice** — a route to a performed narration (partner agent, TTS,
     the user's own recording — see `CAPABILITIES.md`).
   - **Motion renderer + headless browser** — an HTML/GSAP renderer
     (reference: HyperFrames) driven by a headless Chrome/Chromium.
   - **Transcription with word timings** — local ASR (reference:
     faster-whisper) or a fallback.
   - **ffmpeg** — probing, muxing, frame extraction, silence detection.
2. For each capability you lack, choose the free alternative from
   `CAPABILITIES.md`. If a capability has *no* workable route in your
   environment, say so now and stop — do not improvise mid-build.
3. Announce your route to the user in one short message: renderer, voice
   route, data route, and every substitution with its quality delta.

**Gate:** Every capability has a named route; every substitution has been
announced. **Outputs:** your route summary (keep it — it goes in the build
note).

---

## Phase 1 — Stats pull

**Goal:** One verified data file that every later number traces back to.

**Inputs:** GitHub username, target year.

**Steps:**

1. Pull the contribution data for Jan 1 → today (or Dec 31) of the target
   year. Reference route: GitHub GraphQL `contributionsCollection` (totals,
   `contributionCalendar` with per-day counts) + REST for per-repo authored
   commits (`commits?author=<username>&since=…`). The `gh` CLI can carry both.
2. Compute and record, at minimum:
   - total contributions for the year **and** the prior year's total
     (the contrast is the story's spine);
   - per-day counts for the whole window (the heatmap's raw material);
   - per-month totals;
   - active days / days in window;
   - longest streak (start, end, whether still running at pull time);
   - busiest single day (date + count);
   - authored commits under the user's own name (author-filtered — *not*
     all-author totals, which are inflated by forks and imported history);
   - pull requests opened; repositories created in the year;
   - top repos by user-authored commits (the leaderboard; note any repo the
     user would consider internal — they get an editorial say in Phase 2).
3. Save the raw pull as `stats.json` and a human-readable digest as
   `stats-summary.md`, in the project folder. Record the pull date, the
   window, and the sources used. Report discrepancies (e.g. API buckets that
   count differently) in the summary — do not smooth them over.

**Gate (all must hold):**
- The per-day cells in `stats.json` **sum exactly** to the reported total
  contributions.
- Monthly totals sum to the same total; active-day count equals the number of
  non-zero days; the stated longest streak recomputes from the per-day data.

**Outputs:** `stats.json`, `stats-summary.md`.

---

## Phase 2 — Script + storyboard

**Goal:** The 8-beat Wrapped arc, derived from the data — and the user's
approval, which locks it.

**Steps:**

1. Start from `templates/storyboard-template.md`. Fill the beats from
   `stats-summary.md` only:
   1. **The seed** — the year's first trickle ("January <year>. One
      contribution."). Quiet, alone, one green square.
   2. **The total** — the counter lands hard on the year total; beneath it,
      the prior year's total as the punchline contrast.
   3. **The ramp** — monthly bars in order; the biggest month overshoots.
      Narrate the first, second, and peak months; show them all.
   4. **The streak** — longest run of days, dates, "still running" if true.
   5. **The grind** — active days / days in window; the busiest day flares.
   6. **The work** — authored commits, PRs, repos created; the leaderboard
      (top repos by authored commits; apply the user's editorial call on
      internal-sounding repos — ask if unsure, it's one line to change).
   7. **The heatmap** — one spoken line ("Every square is a day."), then the
      voice rests and the real heatmap fills the screen.
   8. **The bookend** — mirror beat 1 ("January: one. December: a streak
      still running."), credit line, hold to black.
2. Write the narration with **every number spelled out in words**
   ("ten thousand, seven hundred and four") — TTS and human voices both read
   digits unreliably; spelled-out numbers are the single biggest quality
   lever in this production. Target ~130–150 words, ~60 seconds.
3. Mark each scene's visual, on-screen text, and narration line in the
   storyboard table, per the template.
4. **Show the user the script and storyboard. Get explicit approval.**
   Apply any edits they ask for, then declare the script **locked**.

**Gate:** User approval on record; every number in the script traces to a
figure that passed the Phase 1 gate.

**Outputs:** `storyboard-v1.md` (locked script + scene table).

---

## Phase 3 — Voice

**Goal:** A performed narration of the locked script whose numbers are
provably correct.

**Steps:**

1. Commission or record the narration via your Phase 0 voice route, using
   `templates/vo-prompt-template.md`. Direction that matters: bright,
   Wrapped-style energy without hype; numbers read *exactly as written*;
   natural pauses between lines (the scenes are timed to them); line 7 is
   one short line and then rest — record the line, the gap is built in the
   edit; the closing line slows down and lands. Two takes if the route
   allows; dry WAV, mono, no music, no effects.
2. On delivery, **transcribe every take** (word timestamps on) and diff the
   transcript against the locked script. Numbers are the failure mode:
   check every single one, word for word. ASR caveat: small models mishear
   function words ("out of" → "at a") and normalise digits — a doubtful
   *wording* gets a second pass with a larger model before you ask for a
   re-record; a wrong *number* is a re-record, full stop. If a take garbles
   a number, say which take, which line, what it should say — surgical
   redos only, same script.
3. Let the user pick the take (recommend one: the take whose pacing best
   fits ~60 s and the heatmap beat). The picked take is the **locked stem**.

**Gate:** The locked take's transcription matches the locked script on every
number; word-timing file exists for it.

**Outputs:** locked VO WAV + `<take>.words.json`.

---

## Phase 4 — Timing map

**Goal:** Scene boundaries measured from the actual recording — the film is
cut to this voice, not to the storyboard's estimates.

**Steps:**

1. From the word timings + a silence pass (`ffmpeg silencedetect`), mark
   each script line's start/end in the locked take and the pauses between
   lines.
2. Assign scenes to lines per the storyboard; note intra-line beats the
   animation must hit (e.g. the total is *spoken* mid-line-2 — the counter
   lands when the words land, not at the line start).
3. Handle the heatmap honestly: if the recorded pause after line 7 is
   shorter than the storyboard's rest, run the heatmap cascade fast and let
   the completed wall carry, dimmed, under the closing scene. **Never**
   stretch or pad the voice to manufacture the gap (Hard Rule 3).
4. Runtime = VO duration + a short end hold (~1.5 s). Write the map as a
   table: scene · VO in/out · spoken text · on-screen text · motion notes.

**Gate:** Every scene boundary traces to a measured timestamp in the locked
take; total runtime computed, not guessed.

**Outputs:** the timing map (in the build handoff or the storyboard file).

---

## Phase 5 — Build

**Goal:** The render: deterministic, data-true, in the Wrapped idiom.

**Reference stack:** HyperFrames (HTML/CSS/GSAP, rendered locally through
headless Chrome) at 9:16, 1080×1920, 30 fps. Fallbacks per
`CAPABILITIES.md` — the *rules below bind regardless of renderer*.

**Steps:**

1. **Design tokens.** Ground: GitHub near-black `#0d1117`; empty cell
   `#161b22`; contribution greens `#9be9a8 / #40c463 / #30a14e / #216e39`
   (count→level thresholds: 0 → empty · 1–9 → `#9be9a8` · 10–24 → `#40c463`
   · 25–59 → `#30a14e` · 60+ → `#216e39` — use them identically in the
   streak strip, the day grid, and the heatmap). Type: Inter (free, OFL) or
   your Phase 0 font route; bold oversized numerals; kinetic entrances;
   count-ups that *land and stop* on the value.
2. **Data binding.** Generate the animation's data from `stats.json`
   programmatically (a small script → a data file the build consumes).
   Never hand-type a number into the build. Re-run the Phase 1 sums on the
   generated data before animating: cell sum = total, monthly sums match.
3. **Heatmap.** Real GitHub layout: 7 rows (Sun–Sat) × week columns, correct
   weekday offset for Jan 1 of the target year, cells in date order,
   populated from the per-day data. No decorative squares anywhere in the
   film — every green cell is a real day with a real count.
4. **Count-ups.** Every animated counter resolves to the exact verified
   value and holds it. (QC will pull the landing frames.)
5. **Captions.** Burned-in captions generated from the **locked script**,
   timed to the Phase 4 map — plus an `.srt` sidecar with the same cues.
   Build in an assertion: packed caption text must equal the locked script
   verbatim, or the build refuses.
6. **Audio.** Mux the locked stem as-is (encode to AAC for the MP4 is the
   only permitted transformation). Music bed: optional, only if the user
   asked, low under VO, and noted in the build note. Default is VO-only.
7. Render the master MP4 (H.264 + AAC). Keep the project source; renders
   must be reproducible from it.

**Gate:** Build-internal data assertions pass; render completes; the file
probes as 1080×1920, 30 fps, expected duration (±0.2 s of the Phase 4
runtime).

**Outputs:** `GitHubWrapped<YEAR>.mp4` + `.srt` + build source.

---

## Phase 6 — QC

**Goal:** Prove the render is what the workflow promised — against the
primary artifacts, firsthand. (Checklist form: `templates/qc-checklist.md`.)

**Checks:**

1. **Specs & decode:** ffprobe the final file (1080×1920, 30 fps, H.264 +
   AAC); full decode with zero errors; frame count = duration × 30.
2. **Audio integrity:** extract the render's audio and cross-correlate
   against the locked stem at ≥5 points spread across the runtime —
   **0 ms offset everywhere**, correlation ≈ 1.0. Any drift or offset
   fails the gate.
3. **Captions:** every SRT cue's text is verbatim locked script; cue onsets
   match the Phase 4 word timings.
4. **Numbers on screen:** pull frames at each count-up's landing moment —
   total, monthly bars, streak, active-days grid, busiest day, commits /
   PRs / repos, leaderboard — and read them. Each must equal the verified
   value exactly.
5. **Heatmap:** re-sum the data the build consumed (must equal the total);
   eyeball the final heatmap frame — the year's shape (e.g. an empty
   January edge) must be visibly true to the data.
6. **Frames review:** pull one frame per scene into a frame-review sheet
   and look at all of them: collisions, caption overlaps, anything
   competing with the closing lines — polish and re-render if found.

**Gate:** All six pass. Any failure → fix the cause, re-render, re-run the
*whole* QC (a re-render invalidates prior checks).

**Outputs:** frame-review sheet + QC results for the build note.

---

## Phase 7 — Deliver

**Steps:**

1. Write the **build note**: renderer + versions, build machine, design
   tokens, how the stats were consumed, every Phase 0 substitution, every
   deviation from the storyboard and why, and the QC verification record
   (specs, offsets, sums — the actual measured values, not "checked OK").
2. Deliver to the user's chosen location: the MP4, the SRT, the
   frame-review sheet, and the build note, alongside the run's working
   papers (stats, storyboard, timing map) if the location is a project
   folder.
3. Report to the user: what was made, where it is, the headline verified
   numbers, and anything they should know (substitutions, deviations).
   Then stop. **Publishing is the user's move** (Hard Rule 6).

**Gate:** Build note complete; files present at the destination; sizes
verified after any transfer (checksum where the route allows).

---

## Appendix — the 2026 reference run, in one paragraph

Stats pulled Dec 2, 2026 (GraphQL + REST): 10,704 contributions, per-day
cells summing exactly. Storyboard locked the same evening; the voice (a
partner agent, two scripts × four voices in the sibling production pattern;
two takes of one voice here) was transcribed and number-checked, Take 2
locked at 57.36 s. Timing map measured from the take's word timings. Built
Dec 3 on the fallback machine when the first-choice machine lacked a
headless browser — announced, not smuggled — with HyperFrames 0.10.10 +
GSAP + headless Chrome, Inter, the tokens above. QC: 1,767 frames decoded,
audio offset 0.0 ms at six probe points, every landing frame read, heatmap
re-summed to 10,704. One polish re-render for two caption collisions.
Delivered, unpublished. Full artifacts: `example-2026/`.
