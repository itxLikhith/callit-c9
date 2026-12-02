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

This project was built and iterated with **JetBrains Air** as the coding-agent
harness. Work happened in JetBrains Air sessions (web/IDE), and the project's
step-by-step build chronology — prompts, agent runs, and reviews — is captured
under `.air/` as supporting evidence. See `.air/BUILD-CHRONOLOGY.md`.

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
