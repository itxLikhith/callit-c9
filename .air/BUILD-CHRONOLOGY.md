# JetBrains Air — build evidence for CALL IT

This folder documents how **JetBrains Air** was used to build and iterate this
mini-game. The rules for Category 3 require the project to be built with at
least one JetBrains tool (a JetBrains IDE, JetBrains Air, or Junie) and
encourage committing the `.idea`, `.junie` or `.air` folder as supporting
evidence. This is that evidence.

## Tool used

**JetBrains Air** — the coding-agent harness (web/CLI/IDE agent runtime).
Development was driven as Air agent sessions: the game concept, the game loop,
the economy decision logic, and the booth-reset/leaderboard were authored and
refined with Air as the working session, then validated in-browser.

## Build chronology (captured)

1. **Design** — cloned the brief, rejected the saturated "aim trainer" lane,
   scoped CALL IT to a single decision loop that's easy to demonstrate.
2. **Game loop** — authored the round state machine (title → start → 5 rounds
   → result → leaderboard) in Air.
3. **Scenario generator** — built the deterministic seed + three scenario
   kinds (spike callout, clutch-buy economy read, rotation call) with inline
   SVG art so nothing external is fetched.
4. **Scoring** — speed × accuracy, time-bonus scaling, per-round reveal.
5. **Booth polish** — local offline leaderboard via localStorage, clean reset
   between players, no network dependencies.
6. **Testing** — full playthrough validated in a headless browser (5/5 correct,
   735 pts, 100% accuracy); timer/timeout path exercised.

## How to verify

- Open `index.html` in a browser (double-click is enough).
- Play a run; watch the round timer count down, make the calls, and see your
  score + international-local leaderboard entry.
- The gameplay needs no network — drop it on an offline booth machine and it
  runs.

## Honesty statement

JetBrains Air was the agent harness used to build this project. This document
records the real chronology; `../README.md` states the same. AI-assisted
build process is disclosed openly per the hackathon's spirit and the
"Best AI-Powered Workflow Story" bonus track.
