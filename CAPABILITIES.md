# CAPABILITIES.md — Routes & free fallbacks

The 2026 reference production used a specific stack. **Your environment will
differ.** This matrix names, for each capability the workflow needs, the
reference route and the free alternatives to reach for when you don't have it.

## The substitution rule (read first)

1. **Suggest, don't smuggle.** When you substitute, tell the user *before
   building*: what you're swapping, what you're swapping it for, and the
   honest quality delta ("local TTS will sound flatter than a performed
   voice"; "ffmpeg route means simpler motion"). The user can always say no,
   supply the missing piece themselves, or accept the delta.
2. **Free means free.** Every alternative below is free to use (open-source,
   free tier, or built into the OS). If an alternative's licence has
   conditions (one does — see Remotion), check them and say what you found.
3. **Record it.** Every substitution lands in the build note (Phase 7).
   A future reader should be able to reconstruct exactly how this cut was
   made.
4. **A missing capability is a Phase 0 finding, not a Phase 5 surprise.**
   Inventory first; if a capability has no workable route at all, stop and
   tell the user rather than improvising mid-build.

---

## 1. Voice / narration

| | Route |
|---|---|
| **Reference (2026)** | A partner agent on the user's agent network ("Instinct") performed the locked script — two takes, dry WAV 24 kHz mono. A directed performance: energy notes, numbers read exactly as spelled. |
| **Free alternatives** | **Piper** — offline neural TTS, many free voices, runs on CPU; the strongest fully-free default. **edge-tts** — free, uses Microsoft's online neural voices; needs network, unofficial API. **Coqui XTTS / F5-TTS** — local, higher quality, can clone a voice from a short sample (only clone a voice you have the rights to). **OS built-in TTS** (`say` on macOS, SAPI/SpVoice on Windows, `espeak-ng`/`spd-say` on Linux) — robotic; last resort, and say so. |
| **Human route** | **The user records it themselves** — a phone voice memo of the locked script beats any TTS for a personal Wrapped. Offer this explicitly; some users prefer it, and it costs nothing. |
| **If the user has one** | A licensed voice clone / studio voice they already own rights to. |
| **Quality deltas** | TTS misreads numbers more often than a directed performer — which is why Phase 3's transcription gate exists on *every* route. Flat TTS also flattens the "enjoying the numbers" energy; mitigate with the spelled-out script and line-level direction (rate/pitch per line where the tool allows). |

## 2. Motion renderer

| | Route |
|---|---|
| **Reference (2026)** | **HyperFrames** (HeyGen) — HTML/CSS/GSAP compositions rendered deterministically to MP4 through headless Chrome. Apache-2.0, free. |
| **Free alternatives** | **Remotion** — React-based, excellent, free for individuals and small teams; its licence is *not* open-source for larger/commercial use — check the current terms against the user's situation and report what you find. **Plain ffmpeg + ASS captions + generated PNG frames** — no animation engine: render scenes as stills (any HTML→PNG or drawing route), animate count-ups as frame sequences, assemble with ffmpeg xfade/zoompan. More labour, total control, zero dependencies. **MoviePy** (Python, MIT) — programmatic video composition; good for count-ups and overlays, weaker at fine kinetic type. |
| **Quality deltas** | The ffmpeg/MoviePy routes cost the GSAP easing polish — entrances get simpler. The workflow's gates don't care: count-ups still land exact, captions still verbatim, heatmap still data-true. Say which delta you're accepting. |

## 3. Headless browser (for HTML-based renders)

| | Route |
|---|---|
| **Reference (2026)** | System Google Chrome, driven via Puppeteer (`PUPPETEER_EXECUTABLE_PATH`). |
| **Free alternatives** | **Puppeteer-bundled Chromium** — `npx puppeteer browsers install chrome` downloads a matched build, free. **Playwright's Chromium** — `npx playwright install chromium`, free. Any system Chromium/Firefox the renderer supports. |
| **Watch for** | A machine with Node but *no* browser is the classic stall (it decided the 2026 build machine). Check in Phase 0, not at render time. If installing a browser is blocked, switching build machines — with the user's knowledge — beats fighting the install. |

## 4. GitHub data access

| | Route |
|---|---|
| **Reference (2026)** | Authenticated `gh` CLI / GraphQL `contributionsCollection` + REST, using the user's own token. Full data incl. private-repo contributions (as the user's settings allow). |
| **Free alternatives** | **Public REST/GraphQL without auth** — works for public data at low rate limits; private contributions are invisible, so totals will undercount for many users — *say so, and say by how much you can't know*. **User-exported data** — the user opens their own github.com contributions graph / Settings → Export account data and hands you the result; zero credentials shared, always an option worth offering. |
| **Hard line** | Never ask the user to paste a token into chat or a file you control. Use the environment's approved credential flow, or drop to a route that needs no credential. |

## 5. Transcription & word timings

| | Route |
|---|---|
| **Reference (2026)** | **faster-whisper** (local, free) — `tiny.en` for the number diff, a larger model to adjudicate doubtful words; word timestamps on. |
| **Free alternatives** | **whisper.cpp** — same models, lighter runtime. **OpenAI-whisper** (the original Python package) — slower, same job. Any ASR your environment already has. |
| **No-ASR fallback** | **Manual timing:** `ffmpeg silencedetect` gives you every pause; with the locked script's line order and the pause map you can place line boundaries to ~0.1 s, then refine scene-internal beats by listening/energy. Slower, workable, and honest — the timing map just carries wider tolerances, noted in the build note. |
| **Watch for** | ASR normalises and mishears: digits come back as digits (good for the number diff) but function words wobble. Adjudicate wording doubts with a bigger model before ordering a re-record (Phase 3). |

## 6. Fonts

| | Route |
|---|---|
| **Reference (2026)** | **Inter** (SIL OFL, free) — weights 400–900, the Wrapped idiom's clean sans. |
| **Free alternatives** | System sans (SF Pro / Segoe UI / DejaVu Sans / Liberation Sans), or any OFL grotesque (Archivo, Manrope, IBM Plex Sans). |
| **Delta** | Minor. Keep it bold, keep numerals tabular if the font offers them, move on. |

## 7. Everything else

- **ffmpeg** is assumed throughout (probe, mux, frames, silence). It is
  free and nearly universal; if genuinely absent, `imageio-ffmpeg` (pip)
  bundles a binary, or use your platform's equivalent and note it.
- **A machine to build on.** The render is CPU work; any machine with the
  renderer + browser route qualifies. Building on a *different* machine
  than the project lives on is normal — checksums after transfer, noted in
  the build note.
- **Music bed** is optional and off by default. If the user wants one: only
  tracks they have rights to, or openly-licensed music (e.g. CC-BY, credited
  on screen / in the build note). Never reach for a commercial track because
  it "fits".
