# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

"Zack and the Zombie" is a static, single-file educational web game teaching children social-emotional learning (SEL) concepts around bullying awareness, developed under the "No Bulliez Pleaze!" brand. There is no build step — everything lives in `index.html`.

## Running the Project

Open `index.html` directly in a browser. No server, no install, no build. The app works fully offline.

## Architecture

The entire application is a single `index.html` file containing inline CSS, inline JavaScript, and HTML. There are five mini-games. Four of them (`leftout`, `speakup`, `feelings`, `nameit`) share a single `Game(questions, options)` factory and follow a turn-based question/answer pattern. The fifth (`grabgood`) is a real-time arcade game and lives outside the factory as its own self-contained IIFE module — do NOT try to shoehorn it back into the factory.

### Screen Flow

`goTo(screenId)` switches visibility between seven screens:
- `titleScreen` → `hubScreen` → one of five game screens → per-game results → back to hub
- `goTo()` also calls `grabgood.stop()` when leaving `grabgoodScreen`, to cancel the RAF loop and detach pointer listeners. Don't bypass `goTo()` for navigation away from the arcade game.

### The Game factory

`Game(questions, options)` returns `{ start }` and closes over per-game `step` and `score`. It renders the shared shell (progress region + reaction-bar + feedback-box + next-button) and delegates the parts that differ to options:

- `progressHTML(step, total, score)` — progress dots vs. score line
- `questionCardHTML(q)` — `.scene-card` (G1/G2) vs. `.nameit-card` with the yes/no buttons inline (G3) vs. `.feelings-card` condensed scenario+question (G5)
- `choicesHTML(q)` — `.choice-btn` column (G1/G2/G5) vs. empty string (G3 buttons live inside the card)
- `choiceSelector` — `.choice-btn` or `.nameit-btn`; used to wire click handlers and disable buttons after a pick
- `reactionBarFirst` — `true` for G3 (bar above card); default below
- `omitReactionBar` — `true` for G5; suppresses the entire reaction-bar (Zack + Z + bubbles) above/below the card. In this mode, `pick()` instead injects a small Z avatar (`.z-mini`) inside the feedback box using `reactionFor().z`. `cyanPre` and `greenPre` are not read when omitted (set them to safe empty values). Used when the game wants a lighter UI with no characters pre-pick.
- `cyanPre(q)`, `greenPre` — initial pre-pick text for the two reaction-bubbles (ignored when `omitReactionBar`)
- `correctTitle`, `wrongTitle` — feedback box headings
- `evaluate(q, i)` — returns `{ correct, feedback }`. For G3, adapts `{s,b,e}` → DOM-button index via `(i === 0) === q.b` (yes-btn is index 0). For G5, compares `i === q.correct` and picks `q.feedback.right`/`q.feedback.wrong`.
- `reactionFor(q, correct)` — returns `{ zack, z, zm, zm2 }`. Per-question for G1/G2 (reads `q.good`/`q.bad`); static for G3/G5. When `omitReactionBar`, only the `z` key is read (for the inline avatar); the rest can be empty strings.

Four instances at module scope: `leftout`, `speakup`, `feelings`, `nameit`. `startGame()` calls `<instance>.start()` then `goTo(...)`. Click and next-button handlers are wired via `addEventListener` after `innerHTML` — no inline `onclick` and no `pickG[n]`/`g[n]step` globals.

### Five Mini-Games

| Game | Data | Instance | Screen ID | Type | Topic |
|------|------|----------|-----------|------|-------|
| Nobody Sits Alone | `G1` | `leftout` | `leftoutScreen` | Factory | Inclusion at lunch (3 scenes, score 0–3) |
| Speak Up! | `G2` | `speakup` | `speakupScreen` | Factory | Upstander intervention (3 scenes, score 0–3) |
| Feelings Detective | `G5` | `feelings` | `feelingsScreen` | Factory (lighter UI via `omitReactionBar`) | Empathy/feelings vocabulary (8 multi-choice, score 0–8) |
| Name It! | `G3` | `nameit` | `nameitScreen` | Factory | Bullying vs. normal conflict (7 T/F, score 0–7) |
| Grab the Good | `KIND_WORDS`/`MEAN_WORDS` | `grabgood` | `grabgoodScreen` | Arcade IIFE | 60s real-time tap-to-grab (target score 12) |

Hub order: `leftout → speakup → feelings → nameit → grabgood`. `renderResults()` displays the same order.

### Question shapes

G1/G2 (multi-choice):
```js
{
  emoji, bg, title, story, question,
  choices: [{ text, correct, feedback }],
  good: { zack, z, zm, zm2 },   // image keys + cyan/green bubble messages
  bad:  { zack, z, zm, zm2 }
}
```

G3 (yes/no): `{ s, b, e }` — scenario, boolean (`true` = is bullying), explanation. The G3 config's `evaluate` and `reactionFor` adapt this shape; the data array stays terse.

G5 (multi-choice, condensed):
```js
{
  scenario, question,
  choices: ["😞 emoji + label", ...],   // 4 strings, emoji prefix inline in text
  correct: 0|1|2|3,                       // index of correct choice
  feedback: { right, wrong }              // tailored per outcome
}
```
No `bg`/`title`/`story` block — the lighter UI surfaces only scenario + question. No `good`/`bad` reaction objects either — `reactionFor` returns a static `z_happy`/`z_thinking` pair for the inline avatar.

### Reaction-bar mapping

When `pick()` runs (and `omitReactionBar` is not set), the factory writes `rx.zm2` to the cyan bubble (`_zb`, next to Zack) and `rx.zm` to the green bubble (`_zb2`, next to Z). The cross-mapping is intentional — preserve it when editing `reactionFor` configs.

When `omitReactionBar` IS set (G5), the reaction-bar isn't emitted at all; instead `pick()` injects `<img class="z-mini">` at the top of the feedback box using `IMGS[rx.z]`. The bubble messages (`zm`, `zm2`) and Zack image (`zack`) are unused in this mode.

### Image map

`IMGS` uses **snake_case** keys mapped to image src strings: `zack_happy`, `zack_worried`, `zack_confident`, `z_happy`, `z_sad`, `z_thinking`, `hand_open`, `hand_closed`. Factory configs reference these as strings via `rx.zack` / `rx.z`; the factory does `IMGS[rx.zack]` for the actual src. The `grabgood` module reads them directly (e.g. `IMGS.hand_open`). Hand sprites are preloaded in `window.onload` via `new Image()` to avoid first-grab flicker.

### Element ID conventions

Inside game screens, ids follow `${prefix}_${type}` and are emitted by the factory. Prefixes in use: `g1` (leftout), `g2` (speakup), `g3` (nameit), `g5` (feelings). (`g4` is skipped — the arcade game uses its own `gg_*` ids.)
- `g[n]_zi` / `g[n]_zi2` — Zack and Z reaction-bar images (not emitted when `omitReactionBar`)
- `g[n]_zb` / `g[n]_zb2` — cyan and green reaction-bubbles (not emitted when `omitReactionBar`)
- `g[n]_fb` — feedback box
- `g[n]_nb` — next button

### Completion

For factory games, `complete(score, total, gameKey)` is called once `step` exceeds the question count. It records the play into `results[gameKey] = { score, total }`, calls `saveProgress()`, and renders a per-game results card (star tier ≥90% / ≥60% / else, plus a per-game message from the `msgs` table keyed by `gameKey`). The arcade game has its own `grabgood.renderComplete()` (see Grab the Good section below) which writes the same `{ score, total }` shape plus extra fields, so the rest of the system treats all five games uniformly.

When `allDone()` returns true (all five keys present in `results`), the per-game card adds a "See Final Results 🏆" button alongside "Back to Hub", and a matching finale card on the hub becomes visible. Both lead to `resultsScreen` / `renderResults()`, which renders five rows (icon, name, stars, score) plus a total-stars-out-of-15 summary. Per-game and aggregate share `starTier(score, total)` for tier math. Aggregate-message thresholds: ≥13 = "extraordinaire", ≥10 = "champion in training", else "keep going" — chosen to preserve the prior 83%/67% feel against the new 15-star ceiling.

### Hub state

`refreshHub()` runs on every `goTo('hubScreen')`. For each mission card (identified by `data-game="leftout|speakup|feelings|nameit|grabgood"`), if `results[key]` exists it sets the badge text to ⭐-tier and adds the `.completed` class (green tint + solid green border); otherwise it resets the badge to "GO!" and removes `.completed`. It also toggles the `#hubFinaleCard` visibility based on `allDone()`. Cards stay clickable in both states — completed missions can be replayed, and replays overwrite per latest-score semantics.

### Persistence

`results` is persisted in `localStorage` under the key `nbz_progress` as JSON:
```js
{
  leftout:  { score: 3, total: 3 },
  speakup:  { score: 2, total: 3 },
  feelings: { score: 7, total: 8 },
  nameit:   { score: 6, total: 7 },
  grabgood: { score: 12, total: 12, kind: 14, mean: 2 }   // grabgood adds raw kind/mean counts
}
```

- `loadProgress()` runs synchronously at script init (before any render) and `Object.assign`s saved data into `results`. Wrapped in try/catch so unavailable/corrupted storage degrades silently to in-memory only.
- `saveProgress()` runs at the end of every `complete()` call. Same try/catch.
- `resetProgress()` is wired to the "Start Fresh 🔄" button on the aggregate screen. Native `confirm()` dialog, then mutates `results` in place (it's `const`-bound) and `removeItem`s the storage key. Returns the user to the hub for `refreshHub()` to redraw fresh state.
- **Latest-score semantics**: completion (`complete()` for factory games, `grabgood.finish()` for the arcade game) always overwrites `results[gameKey]` with the most recent play — it does NOT keep best-of. This is intentional Learning Lab framing: current understanding matters more than lifetime peak. Don't switch to "best score wins" without product discussion.

## Grab the Good (Game 4 — arcade architecture)

`grabgood` is a self-contained IIFE module exposing `{ start, stop }`. It does NOT use the `Game()` factory — it has no questions, just a real-time loop.

### Loop

- 60-second round (or earlier game-over — see Fail state below), tracked via accumulated `dt` (clamped to 100ms/frame) so backgrounded tabs don't auto-fail the round.
- `requestAnimationFrame(tick)` drives word movement and spawn scheduling.
- Spawn interval ramps from 1700ms → 500ms; fall speed ramps from 60 px/s → 290 px/s; kind-word ratio drifts from 60% → 55% across the round (`phase = elapsedMs / ROUND_MS`). The end of the round is intentionally frantic.
- Words are absolutely-positioned `<div>`s inside `#gg_stage`; positions updated via `transform: translate3d(...)` for hardware acceleration.

### Input

- **Pointer Events** unify mouse and touch — same `pointermove`/`pointerdown` code path for both.
- `cursor:none` on the stage hides the OS cursor; the zombie hand sprite IS the cursor.
- `touch-action:none` on the stage prevents scroll/zoom hijack on mobile.
- The hand follows `pointerX` (clamped to stage width). On `pointerdown`, `closeFist()` swaps `IMGS.hand_open` → `IMGS.hand_closed` for 180ms, and `grabAt()` checks bbox overlap between the top portion of the hand (the "grab zone") and any active words.
- Multi-grab: a single tap consumes ALL words inside the grab zone simultaneously. This is intentional — rewards positioning, penalizes swinging through clusters of mean words.

### Scoring

- Track `kindGrabs`, `meanGrabs`, and `missedKind` separately during the round.
- On normal finish: `score = max(0, min(12, kindGrabs - meanGrabs))`, `total = 12`. Mean grabs subtract 1 each from net score; missed kind words don't directly subtract (they feed the fail state instead).
- On game-over finish: same formula then capped at 5 (`min(5, score)`) so the saved tier can never exceed 1 star. Failure is meaningful in the aggregate without being fully zero'd out.
- Persisted shape: `{ score, total, kind, mean, missed, gameOver }`. Extra fields are read by `renderResults()` (shows `${r.kind}⚡` instead of `${r.score}/${r.total}` in the score column for grabgood).
- Star tier uses the shared `starTier(score, total)` — so the arcade game slots cleanly into the 15-star aggregate (5 missions × 3 stars).

### Fail state

- `MISS_LIMIT = 5`. When a kind word falls off the bottom without being grabbed, `missedKind` increments. At >= 5, `tick()` calls `finish(true)` immediately and shows a game-over completion card (orange-bordered, "Too many slipped by!" heading).
- Mean words falling off do NOT count — they're supposed to be ignored.
- The game-over card uses the same Play Again / Back to Hub layout as the normal completion card; only headline, color accent, and the "missed" message vary. Don't fork the markup — keep them together via the `gameOver` flag.

### Lifecycle / cleanup

- `grabgood.start()` MUST run after the screen is active (it reads `stage.clientWidth`). `startGame('grabgood')` calls `goTo('grabgoodScreen')` BEFORE `grabgood.start()` for this reason.
- `grabgood.stop()` is invoked from `goTo()` whenever navigation leaves `grabgoodScreen`. It cancels the RAF, clears pending timers, removes pointer listeners, and clears any in-flight word DOM nodes. Safe to call when already stopped.
- "Play Again" on the completion card calls `grabgood.start()` directly (bypasses `goTo` because we never left the screen).

### Word lists

`KIND_WORDS` (30) and `MEAN_WORDS` (23) are top-level `const` arrays right above the `grabgood` IIFE. Mean words are kept at "everyday cruelty" tier deliberately — weight/identity-based bullying belongs in the discussion-context scenario games, not a 60-second tap loop. If you're tempted to add heavier mean words here, escalate to product first.

## CSS Conventions

CSS variables define the color system:
```css
--green: #44dd00   /* correct / positive */
--cyan:  #00ddff   /* questions / neutral */
--dark:  #0a0f0a   /* main background */
```

Layout is mobile-first with a `max-width: 680px` centered container. Responsive breakpoints adjust padding and font sizes.

## Asset Structure

```
assets/
  logo.png
  hub-bg.jpg
  characters/
    zack-happy.png       zack-worried.png   zack-confident.png
    z-happy.png          z-sad.png          z-thinking.png
    zombie-hand-open.png zombie-hand-closed.png
```
