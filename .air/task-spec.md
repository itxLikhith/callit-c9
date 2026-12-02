# Junie task — review the CALL IT game loop

Run this as a Junie (JetBrains AI coding agent) task so the tool genuinely
touches the code and leaves a verifiable receipt. Bounded scope: review only,
no new features, no scope drift.

## Context

`index.html` in this repo is a single-file booth mini-game ("CALL IT") for the
Cloud9 x JetBrains Sky's The Limit hackathon, Category 3. It runs 5 rounds of
decision-speed calls; score = speed × accuracy; results persist to a local
`localStorage` leaderboard; a second-monitor board tab (`?view=board`) updates
live over BroadcastChannel.

## Your task

1. Open `index.html` and `README.md`.
2. Review the game-loop state machine in the `<script>` block: round advance,
   timer (`startTimer` / `timeUp` / `pick`), scoring, and the result/board
   rendering.
3. Confirm error-handling on three paths: correct call, wrong call, and timeout
   (`timeUp` with `markAnswer(-1,false)` — the fixed bug).
4. Make **only** small, correct refinements you can defend. Good candidates:
   - Guard the `finish()` accuracy division when `state.total === 0`.
   - Ensure `state.timeout` is read once at round start (no mid-round drift).
   - Any console-visible error you find (fix it).
5. Commit your changes with the `Generated-by: Junie (JetBrains)` trailer so
   the receipt is verifiable, and report what you changed in one short note.

## Rule

Do not add features, re-skin, change scoring values, or touch README claims
about which tools were used. Keep the diff small and honest.
