# GitHub Wrapped — the one-shot production workflow

**Point an agent at this repo and it can produce a finished "GitHub Wrapped"
motion video — stats, script, voiceover, animated render, QC — in one run.**

This repo is a *production*, packaged as a workflow. It contains everything an
AI agent (or a human following along) needs to turn one person's GitHub year
into a ~60-second vertical Wrapped-style video: the runbook, the capability
fallbacks, the templates, and a complete worked example.

## For agents: quickstart

1. Read [`WORKFLOW.md`](WORKFLOW.md) and execute it, phase by phase.
2. Do **Phase 0 first** — inventory your own capabilities against
   [`CAPABILITIES.md`](CAPABILITIES.md). If you lack any capability the
   reference production used, pick a free alternative from that matrix,
   **announce the substitution and its quality delta to the user before
   building**, and record it in your build note.
3. Respect the hard rules in `WORKFLOW.md`: every number comes from the
   verified stats file and nothing else; the script locks after user approval;
   the recorded voice is never trimmed, stretched, or re-levelled in the
   render; QC gates are pass/fail — a failed gate means fix and re-render,
   never ship around it.
4. Deliverables: `GitHubWrapped<YEAR>.mp4` + `.srt` + a frame-review sheet +
   a build note. **Publish nothing anywhere without the user's explicit word.**

## What you get

A 9:16 vertical video (1080×1920, 30 fps, ~60 s) in the Spotify Wrapped /
YouTube Recap idiom — GitHub contribution greens on near-black, oversized
count-up numerals that land exactly on the user's real numbers, a narrated
eight-beat arc, and the user's actual contribution heatmap (rendered from
their real per-day data, never decorative squares) as the closing money shot.
Narration is timed from the recording itself: scenes are cut to the voice,
never the other way round.

## The 2026 reference production

[`example-2026/`](example-2026/) holds the complete first run of this
workflow, end to end:

| Artifact | What it is |
|---|---|
| `stats.json` / `stats-summary.md` | The verified data pull (GitHub GraphQL + REST): 10,704 contributions, per-day calendar, monthly totals, streaks, repo leaderboard |
| `storyboard-v1.md` | The locked 8-scene storyboard and narration script derived from those numbers |
| `instinct-vo-prompt.md` | The voiceover commission that produced the narration |
| `Wrapped-Take2.words.json` | Word-level timings of the locked take — the timing map's raw material |
| `GitHubWrapped2026_v1.mp4` | The finished film (58.9 s) |
| `GitHubWrapped2026_v1.srt` | Its captions — the same cues burned into the render |
| `frame-review-sheet.png` | One frame per scene, pulled from the final render |
| `GitHubWrapped2026_v1-build-note.md` | How it was built: renderer, versions, data checks, deviations, verification record |

Headline numbers of the 2026 cut: **10,704** contributions (all of the prior
year: 7) · **88-day** streak, still running · **285 of 337** active days ·
busiest day **364** · **7,583** authored commits · **115** PRs · **20** repos
created. Every one of those numbers was verified against the data file before
it was allowed on screen, and the heatmap's cells re-sum to the total.

## Templates

[`templates/`](templates/) generalises the 2026 run for the next user/year:
`storyboard-template.md` (the 8-beat arc with placeholders),
`vo-prompt-template.md` (the narration commission), and `qc-checklist.md`
(the pass/fail gates as a checklist).

## Credits pattern

A finished Wrapped credits its own production, the way the 2026 cut did:
the user (director — concept, approvals, final cut), the voice (whoever or
whatever performed the locked script), the builder (the agent that ran the
render), and the data (GitHub's own API). If any part was AI-produced, the
film says so — the disclosure is part of the demonstration.

## Licence

See `LICENSE` in this repo. The workflow and templates are free to reuse;
a Wrapped you produce is, of course, yours.
