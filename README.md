# CALL IT — a decision-speed & game-sense mini-game for the Cloud9 booth

CALL IT is a fast, **booth-ready esports mini-game** for the Cloud9 x JetBrains
"Sky's The Limit" Hackathon 2026, **Category 3 (Event Mini Game)**.

The premise is different to the aim-trainer crowd: instead of dots-on-screen
reflex clicking, CALL IT tests the *decision layer* of competitive esports —
reading a live round and **calling the play** before the bar empties.

## How a run works

A fan walks up, plays one ~90-second run, and sees their initials on the local
leaderboard. One mouse. No login. No network.

| Round | What you face | What you call |
|-------|---------------|---------------|
| Spike | A tactical map with the planted spike | Which site is it? |
| Clutch buy | Creds + agent + armor shown | What do you buy? (economy read) |
| Rotation | An enemy flanking on the map | Hold / rotate / flash-retreat / lurk |

Each round has a hard ~2-second window. **Correct + fast scores bigger** than
correct + slow, and a wrong or late call scores zero. The winning loop is
instant: play, see your score, chase the booth record on the next try.

## Category 3 checklist

- **Fast & engaging** — one run is ~60–90s, and the 2-second calls make it
  replayable in the booth line. ✓
- **Intuitive & accessible** — a single mouse click; no tutorial needed. ✓
- **Booth-ready** — resets cleanly between players (initials → run → board),
  nothing breaks under sustained use. ✓
- **Local offline leaderboard** — scores persist in `localStorage`, fully
  offline, zero wifi needed. ✓ (This is the brief's explicit "massive plus".)
- **Complete playable loop** — title → how → run → result/score screen → board. ✓

## Use of JetBrains tools (required)

Category 3 requires the project be built with at least one JetBrains tool (a
JetBrains IDE, **JetBrains Air**, or the **Junie** agent). **Honest status:** the
game was authored with an agent harness, and this repo does not yet carry a
verifiable JetBrains receipt. To satisfy the rule without faking it, open this
repo in a JetBrains IDE (WebStorm/IntelliJ/PyCharm), run the Junie task in
`.air/task-spec.md` (the entrant's Cloud9 registration grants a JetBrains
All-Products Pack + AI / Junie code), and commit the resulting `.idea/` + the
`Generated-by: Junie` commit. `.air/` records the plan and the honest
chronology. See `.air/BUILD-CHRONOLOGY.md`.

- **Second-monitor live leaderboard** — open `index.html?view=board` in a second
  window and it updates live (BroadcastChannel) as players finish; serve over
  HTTP for the cross-window live link (`python -m http.server`).

## Setup & run

No build step, no server, no dependencies. Double-click `index.html`:

- Open `index.html` in any modern browser (or `python -m http.server` if you
  prefer).
- Type 3 initials and hit **START**.
- Call it or lose it.

## Project layout

```
index.html                     # the entire game (inline CSS/JS, deterministic SVG art)
.air/                          # JetBrains Air evidence (build chronology + config)
README.md
LICENSE
```

## Deterministic & demoable

Scenarios are seeded per-day, so the same "match" replays identically for a
judge — no flaky randomness in a live demo. All artwork (tactical maps, agent
+ weapon plates) is generated inline, so there are no external assets to fetch.

## License

MIT — see `LICENSE`.
