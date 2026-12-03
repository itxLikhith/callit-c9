# DESIGN — CALL IT demo video

## Style Prompt
Technical esports broadcast motion-graphics. Dark navy control-room aesthetic —
deep `#0a0e17` base with a glowing "command deck" backdrop (radial cyan-blue
glow, subtle grid). Kinetic, high-energy editorial typography that lands like a
stream overlay, but with the discipline of a product demo. Real game screens
live in glowing "monitor bezel" frames with scanline sheen. Big condensed
headlines kick in hard; UI captions are crisp JetBrains Mono.

## Colors
- `--bg`        `#070a12`  — deep control-room black
- `--deck`      `#0a1533`  — navy deck (matches game panel)
- `--c9blue`    `#2f5bff`  — Cloud9 primary blue
- `--c9cyan`    `#4fd8ff`  — cyan accent (callouts, highlights)
- `--good`      `#37e78a`  — mint green (correct / play / go)
- `--bad`       `#ff5c7a`  — coral red (tension / wrong / timers)
- `--amber`     `#fbbf24`  — amber (credits, warnings)
- `--lilac`     `#a78bfa`  — violet (JetBrains/Junie finale)
- `--muted`     `#8b96ab`  — muted text
- `--ink`       `#eaf2ff`  — near-white ink

## Typography
- **Display / headlines:** Barlow Condensed (800/900) — condensed highspeed.
- **Body / captions:** Inter (500/700).
- **UI / code / tags:** JetBrains Mono (500/700).

## Motion character
Technical / kinetic. Fast snappy entrances (linear-out ease, quick 0.25s),
staggered panel pops, countdown / timer urgency on round captures. Glow pulses
on correct-call confirms. Never floaty and never sluggish. Camera feel: monitor
frames wobble slightly on entrance, then lock. One hero movement per scene.

## What NOT to Do
- No default/bootstrap or generic `#333` / `Roboto` styling.
- No clip-art game icons — the real game screens and inline SVG are the art.
- No more than one animation per element (enter once, hold, exit only on final scene).
- Don't let captions cover the game screens' readable text — captions sit in a
  dedicated band or below the bezel.
- No `Math.random()`, `Date.now()`, or wall-clock in the timeline — deterministic only.
- Avoid equalizer-bar / audio-reactive clichés; let the game screens carry it.
