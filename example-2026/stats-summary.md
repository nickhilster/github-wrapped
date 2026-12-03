# GitHub Wrapped 2026 — Raw Stats (Nik / nickhilster)

Window: 2026-01-01 → 2026-12-02 (America/Toronto). Sources: GitHub GraphQL contributionsCollection + REST via PAT, pulled 2026-12-02. Full data: `stats.json` in this folder.

## Headline numbers (GitHub contribution graph, GraphQL)

- **Total contributions: 10,704**
- Commit contributions (GitHub's strict bucket): 1,404 · PRs: 115 · Issues: 27 · PR reviews: 2 · Repos created: 20
- **Active days: 285 of 337**
- **Longest streak: 88 days** — Sep 6 → Dec 2, 2026 (still running at pull time)
- **Busiest day: Nov 6, 2026 — 364 contributions**
- Weekday vs weekend: 7,207 weekday / 3,497 weekend (67% / 33%)

## Contributions per month

| Month | Contributions |
|---|---|
| Jan | 1 |
| Feb | 271 |
| Mar | 486 |
| Apr | 736 |
| May | 1,102 |
| Jun | 1,106 |
| Jul | 1,127 |
| Aug | 1,064 |
| Sep | 1,749 |
| Oct | 1,611 |
| Nov | 1,420 |
| Dec (1–2) | 31 |

January is essentially empty (1 contribution) — the ramp starts in February and never really stops.

## Commits per repo — read this before quoting any total

Per-repo commit counts (REST `commits?since=…`, all authors) total **86,926**, but that number is dominated by imported upstream history in forks — above all `Teambotics-Inc/hermes-agent` (fork, 73,785 commits dated 2026, **0 authored by nickhilster**). Excluding forks: **10,294** all-author commits. Many of those are agent-authored (Hermes/Codex/Muse commit under other identities — e.g. `clawd-on-mobile-teambotics`: 1,575 commits, only 1 under the nickhilster identity).

**Nik-authored commits** (`author=nickhilster`, measured for the 62 repos with ≥20 commits): **7,583**.

### Top repos by Nik-authored commits

| Repo | Authored | All-author |
|---|---|---|
| nickhilster/ryfine | 906 | 963 |
| nickhilster/portfolio-website | 853 | 862 |
| nickhilster/noah-instinct-review | 791 | 800 |
| nickhilster/ltb-buddy | 718 | 871 |
| nickhilster/kin-ubuntu | 456 | 458 |
| nickhilster/BLOGS | 433 | 437 |
| nickhilster/standing-agents | 421 | 421 |
| nickhilster/teambotics-website | 352 | 373 |
| nickhilster/Code2Motion | 177 | 185 |
| nickhilster/DyKnow | 153 | 153 |

### The 12 product repos (cross-check vs the Dec 2 census)

RyFine 963 ✓ · LTB Buddy 871 (census ~872) · Code2Motion 185 ✓ · DyKnow 153 ✓ · MDownManager 93 ✓ · RedactorBuddy 80 ✓ · Poko 42 ✓ · FileBuddy 31 ✓ · StoryTeller 27 ✓ · CodexSidecar 25 ✓ · Geek Doctor 19 ✓ · claim-checker (Teambotics-Inc) 3 ✓ — the census holds up.

## Repos

- Universe accessible via PAT: **157 repos** (personal + Teambotics-Inc + Teambotics-BackBurner + Teambotics-OSS — all four orgs answered, no access errors)
- **156** created in 2026 or with 2026 activity

## Languages (bytes, non-fork repos — fork totals are upstream-dominated)

HTML 68.7 MB · JavaScript 21.7 MB · TypeScript 18.9 MB · Python 3.3 MB · CSS 2.1 MB · Astro 1.6 MB · MDX 1.5 MB · Kotlin 1.5 MB
(All repos incl. forks: Python jumps to 145 MB — that's the hermes-agent fork's upstream code.)

## First & latest commits of 2026

- **Earliest by committer date (any repo):** Teambotics-BackBurner/headroom-teambotics-mix, 2026-01-07 — "Initial commit: Headroom SDK - LLM context optimization toolkit" (fork/import history, flagged as such)
- **Earliest in his own product line:** nickhilster/ltb-buddy, 2026-01-17 — "Changes" (commit history predates the repo's Jan 24 creation; imported/template start, matches the earlier census note)
- **Latest:** nickhilster/teambotics-website, 2026-12-02 14:08 UTC — "c22: Senate adopts committee report Dec 1, bill at third reading"

## Method notes & discrepancies (reported, not smoothed over)

- The 9,378-contributions anchor was "through Nov 3"; the calendar now reads 10,704 through Dec 2 — consistent with Nov (1,420) + Dec (31) plus late-Nov growth past the anchor date.
- GraphQL's strict commit bucket (1,404) vs calendar total (10,704): GitHub counts these differently (contribution rules, fork/agent-authored commits). All figures are reported as the API returned them.
- Per-day counts, per-repo detail (creation dates, first/latest 2026 commits, per-repo languages) are all in `stats.json`.
