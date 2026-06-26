# Changelog

## 2026-05-09

Add Game 4: Zombie Hand — Grab the Good (real-time arcade mission)

- New 60-second arcade game where the zombie hand follows the cursor; player taps to grab kind words drifting down and avoid mean ones
- Built as a self-contained IIFE module (`grabgood`) outside the `Game()` factory — turn-based factory shape doesn't fit a real-time loop
- `requestAnimationFrame` drives word movement and spawn scheduling; `dt` clamped to 100ms/frame so backgrounded tabs don't auto-fail the round
- Pointer Events (`pointermove`/`pointerdown`) unify mouse and touch into one input path; `cursor:none` + `touch-action:none` on the stage so the hand sprite IS the cursor and the page can't scroll/zoom while playing
- Progressive difficulty ramp across the round: spawn interval 1700ms → 500ms, fall speed 60 → 290 px/s, kind-word ratio 60% → 55%
- Word lists at module scope: `KIND_WORDS` (30) and `MEAN_WORDS` (23) — mean words held at "everyday cruelty" tier deliberately; weight/identity-based bullying belongs in scenario games with discussion context, not a tap loop
- Sprite swap on grab: open → closed → open (180ms); hand element locked to fixed 100×130 frame with `object-fit:contain` and `object-position:center bottom` so the closed sprite anchors at the wrist and doesn't visibly pop or shift
- Per-grab feedback: kind grabs render `✨` burst + 5 radial sparkle particles + green glow + `+1` float; mean grabs render `💔` crack pop + red `-1` float; corner Z portrait swaps happy/sad with a brief scale pulse
- Multi-grab supported: a single tap consumes ALL words inside the grab zone simultaneously (rewards positioning, penalizes swinging through clusters of mean words)
- Fail state: `MISS_LIMIT = 5` missed kind words (mean misses don't count) ends the round early with an orange-themed game-over card; saved score capped at 5 so tier ≤ 1 star, making failure cost real aggregate stars without zeroing out
- HUD shows live timer, ⚡ kind grabs, 💔 mean grabs, 💨 misses (`N/5`), and Z reaction portrait
- Mission 4 hub card (`data-game="grabgood"`, ✋ icon) joins existing missions list — same visual treatment, same `.completed` badge handling via `refreshHub()`
- Persistence shape extends with `{ score, total, kind, mean, missed, gameOver }`; latest-score semantics preserved (overwrites on replay)
- Aggregate Final Results recomputed for 4 missions: total stars now out-of-12, threshold tiers bumped to ≥10 / ≥8 / else; grabgood row shows `${kind}⚡` instead of `score/total` for clarity
- `goTo()` now calls `grabgood.stop()` on navigation away from `grabgoodScreen` (cancels RAF, clears timers, removes pointer listeners, drops in-flight word DOM); safe to call when already stopped
- `startGame('grabgood')` calls `goTo()` BEFORE `grabgood.start()` because the start path reads `stage.clientWidth` and needs the screen active for layout
- Hand sprites preloaded in `window.onload` via `new Image()` to avoid first-grab flicker
- IMGS extended with `hand_open` and `hand_closed` keys (snake_case convention preserved)
- CLAUDE.md updated with full Grab the Good architecture section (loop, input, scoring, fail state, lifecycle) and asset list correction (.png throughout)

## 2026-05-07

Refactor: `Game(questions, options)` factory; add aggregate results, persistence, hub indicators, reset

- Consolidate G1/G2/G3 build/render/pick into a single `Game()` factory with per-game inline configs (G3 keeps its `{s,b,e}` shape via an `evaluate` adapter)
- Add aggregate Final Results screen reachable from per-game completion and from a hub finale card once all three are done
- Persist results in `localStorage` under key `nbz_progress` with latest-score semantics (Learning Lab framing — current understanding, not lifetime best)
- Show per-mission completion indicators on hub cards (star tier in the badge + green tint via `.completed` class)
- Add "Start Fresh 🔄" reset button on aggregate screen with native `confirm()` dialog
- Update CLAUDE.md to reflect factory architecture, persistence, hub state, and the latest-score design decision
