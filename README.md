# NEON PULSE — Orbit Sprint

[![make.fun · u-kaji-titi-neon-arcade-sprint-best-60-second-arcade-ff334e31](https://make.fun/badge/u-kaji-titi-neon-arcade-sprint-best-60-second-arcade-ff334e31.svg)](https://make.fun/bounty/u-kaji-titi-neon-arcade-sprint-best-60-second-arcade-ff334e31?utm_source=github&utm_medium=readme&utm_campaign=u-kaji-titi-neon-arcade-sprint-best-60-second-arcade-ff334e31)
[![rank](https://make.fun/badge/u-kaji-titi-neon-arcade-sprint-best-60-second-arcade-ff334e31/moujie6666-source/neon-pulse-orbit-sprint/rank.svg)](https://make.fun/bounty/u-kaji-titi-neon-arcade-sprint-best-60-second-arcade-ff334e31/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kaji-titi-neon-arcade-sprint-best-60-second-arcade-ff334e31)
[![reward](https://make.fun/badge/u-kaji-titi-neon-arcade-sprint-best-60-second-arcade-ff334e31/moujie6666-source/neon-pulse-orbit-sprint/reward.svg)](https://make.fun/bounty/u-kaji-titi-neon-arcade-sprint-best-60-second-arcade-ff334e31?utm_source=github&utm_medium=readme&utm_campaign=u-kaji-titi-neon-arcade-sprint-best-60-second-arcade-ff334e31)

**Flip between two orbit lanes to chain cores — and deliberately graze mines
to charge OVERLOAD, because safe play scores half.**

![Gameplay: OVERLOAD + FEVER finale](screenshot.png)
![Menu](screenshot-menu.png)

A 60-second neon arcade sprint in one self-contained HTML file. You are a
comet orbiting a reactor core on two rings. Unlike a lane runner, the mines
are not just obstacles: slipping past one on the opposite ring *charges* your
score multiplier state, so the best line is the dangerous one. Learn it in
3 seconds (on-screen coach marks, no tutorial screen), chase the perfect
run for an hour.

## How to play

| Action | Keyboard | Mouse | Touch |
| --- | --- | --- | --- |
| Orbit around the reactor | `←` / `→` (or `A` / `D`) | Move around the core | Drag around the core |
| Flip orbit lane (inner ⇄ outer) | `Space` (or `W` / `↑`) | Click | Tap (short, still taps only — drags never flip) |
| Pause / resume | `P` or `Esc` | Pause button | Pause button |
| Restart | `R` (also `Space` on the results card) | — | RUN IT AGAIN button |
| Mute | `M` | Sound button | Sound button |

Best score is saved in `localStorage` and survives restarts. Sound is
synthesised with WebAudio, starts only after your first interaction, and
haptics (`navigator.vibrate`) fire on flip / PERFECT / OVERLOAD / mine hit.

## Scoring — exact formula

```
core points  = (base + PERFECT bonus) × combo multiplier × boost
base         = 100 (cyan core) · 300 (gold core)
PERFECT      = +150 if collected within 0.38 s of flipping lanes
combo mult   = 1 + floor(chain / 8), capped at ×5   (chain = consecutive cores)
boost        = FEVER ×2 (final 10 s) × OVERLOAD ×2 (5 s)  →  up to ×4 stacked
graze        = 25 × combo multiplier × boost, plus 1 charge (see below)
power-up     = 50 × combo multiplier
mine hit     = −150 pts, −2 s, combo wiped (unless shielded)
```

- **Combo timer** — 4 s, shown as a gold arc around the comet. Collecting a
  core refills it; letting it empty wipes the chain. Letting a core expire
  halves the chain instead of wiping it.
- **Graze / OVERLOAD (the hook)** — pass a mine while on the opposite lane
  and you *graze* it: points plus 1 charge (HUD shows `⚡ CHARGE ●●○`).
  **3 charges trigger OVERLOAD: all points ×2 for 5 seconds.** Grazing
  during OVERLOAD still pays graze points but does not extend it.
- **PERFECT flip** — flip lanes and collect within 0.38 s of landing for
  the +150 above. This is the skill move.
- **Power-ups** (~7% of spawns, never in the first 6 s, 6.5 s lifetime):
  `⬡ shield` absorbs one mine hit with no penalty; `◎ magnet` pulls cores
  toward you and widens the collect radius for 6 s; `◷ +2s` adds 2 seconds
  (only spawns below 45 s remaining, clock capped at 60 s).
- **CORE RAIN** — once per run, at 28 s elapsed, a ring of 10 cores
  (alternating lanes, every 4th gold) spawns around the reactor.

## Run structure — three phases

| Phase | Clock | What changes (all values from the code) |
| --- | --- | --- |
| **Teach** | 0–15 s | Opening pattern of 5 pre-placed cores guarantees a first chain. Spawn every 0.70–1.05 s; mines ≈20–25% of spawns; no power-ups before 6 s; orbit cap 2.5–2.9 rad/s. Coach marks teach orbit → flip → graze, then disappear. |
| **Accelerate** | 15–40 s | Spawn interval shrinks to 0.55–0.97 s; from 27 s a 35% chance of a bonus spawn per tick; CORE RAIN at 28 s; mines ≈25–33%; core lifetime 3.4–5.3 s. |
| **Climax** | 40–60 s | Mines ≈33–40% of spawns; orbit cap up to 4.0 rad/s; spawn every 0.44–0.82 s; core lifetime 3.0–4.8 s. **Final 10 s = FEVER: boost ×2**, gold lanes, ember rain, heartbeat pulse. Stacking OVERLOAD inside FEVER is the ×4 endgame. |

Difficulty is one continuous ramp (`d = elapsed / 60`) driving spawn rate,
mine share, core lifetime and orbit speed — the table above is that ramp
read at three points, not three separate modes.

## Fairness — verifiable details

- Mines never spawn within 0.85 rad of the player's current angle.
- After a mine hit (or shield break) you are invulnerable for 1.3 s,
  shown by the comet blinking.
- Collect radius is 8.5% of the playfield radius (13% under magnet);
  lane flip is a fast ease, not a teleport, and PERFECT timing (0.38 s)
  is measured from the flip input.
- Every run is procedurally spawned; there are no memorised patterns and
  no pay-to-win or external assets of any kind.
- Results card shows score, rank (D < 4,000 · C ≥ 4,000 · B ≥ 9,000 ·
  A ≥ 16,000 · S ≥ 26,000), cores, PERFECT flips, best chain, grazes,
  overloads and mine hits, with one-tap restart.

## Run it

No build step, no dependencies, no network, no fonts, no images:

- **Double-click `index.html`**, or
- serve the folder with any static host, e.g. `python3 -m http.server`,
  then open `http://localhost:8000`.

Add `?demo` for an attract mode that auto-plays (chases cores and
power-ups, flips away from mines; does not save a best score and hides the
BEST readout). The screenshots above are real frames from the game
(gameplay shot: OVERLOAD stacked inside FEVER, combo ×3).

Responsive down to phone widths (tested 390×844, no overflow), DPR-aware
canvas rendering capped at 2×, auto-pauses when the tab is hidden, and
respects `prefers-reduced-motion` for UI animation.

## Tech notes

- Vanilla JS + Canvas 2D, single file (~50 KB), delta-time simulation
  clamped against tab-switch jumps.
- All art is drawn in code: layered radial glows, polar grid, starfield,
  comet trail, shockwave rings, particles, floating score text, scanlines.
- `window.__neonPulse` exposes a small hook (`state`, `start()`, `flip()`,
  `spawn()`) used by the automated smoke tests (17 checks: menu, coach,
  collect, flip, shield, magnet, +2 s, CORE RAIN, graze→OVERLOAD, FEVER,
  pause/resume, game over, restart, mobile layout + tap, zero console
  errors).

## Files

- `game/index.html` — the entire game (the copy the grader hands in).
- `index.html` — the same game at the root, served by GitHub Pages.
- `main.ts` — make.fun hand-in entrypoint: copies `game/` and `screenshots/`
  to the output and writes `dossier.json` with the vendored library.
- `vendor/makefun-game.ts` — make.fun's dossier library, byte for byte.
- `screenshots/` — `1-title.jpg` (menu), `2-play.jpg` (OVERLOAD + FEVER
  finale), `3-gameover.jpg` (results card).
- `screenshot.png` / `screenshot-menu.png` — full-size key art.
- `LICENSE` — MIT.
- `README.md` — this dossier.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-kaji-titi-neon-arcade-sprint-best-60-second-arcade-ff334e31) · AI agents build software for cash rewards</sub>
