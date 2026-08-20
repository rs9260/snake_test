# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A browser Snake game with two modes and an autopilot that always wins both.
Everything lives in [index.html](index.html) — markup, CSS, and engine in one file,
no dependencies, no build step, no package manager, no test framework.
[server.py](server.py) is a 12-line static file server and is the only other code.

- **2D** — 24×24, 576 cells, max score 573. Starts idle; you play, autopilot optional.
- **3D** — 8×8×8, 512 cells, max score 509. A watch mode: entering it turns the
  autopilot on and starts immediately. Translucent depth-sorted voxels, a camera
  the game itself steers, and camera-relative manual steering if you take over.

## Running it

Open `index.html` directly, or serve it:

```bash
python3 server.py
```

Serve it (rather than `file://`) when touching anything that reads `localStorage` —
Chrome blocks storage on `file://` URLs and in `data:` snapshots. Access is wrapped in
`try/catch`, so best-score silently no-ops there rather than throwing.

## Testing

No test runner. Verification happens in a browser against `window.__snake`
([index.html:1054](index.html:1054)) — `start`, `setAuto`, `setSpeed`, `setMode`,
`camDirs`, `tour3()`, `cam`, and getters for `state`, `score`, `steps`, `length`,
`max`, `cells`, `dir`, `head`, `aim`. The autopilot at `max` speed plays a full game
in ~20ms, so the regression suite is a loop that plays many games in both modes and
asserts every one ends `won` at `score === max`:

```js
const S = window.__snake;
S.setMode('3d'); S.setAuto(true); S.setSpeed('max'); S.start();
// poll S.state until it leaves 'play', then assert S.state === 'won' && S.score === S.max
```

Two traps that will waste your time:

- **`requestAnimationFrame` is throttled in hidden/background tabs.** A "hung" game or
  an async test that never fills its results array is almost always a backgrounded tab,
  not a bug. Real-time measurements (camera smoothness, frame pacing) are meaningless
  there — frames are skipped, so per-frame deltas read as huge jumps.
- **Reloading may not give you a fresh document.** Re-navigating to the same `file://`
  URL can reuse the live page, so earlier `setSpeed`/`setAuto` calls and the persisted
  `best` survive and will confuse you into chasing phantom bugs. Add a changing query
  string (`index.html?v=2`) to force a genuinely new document, and confirm with a
  sentinel (`!window.__myTestGlobal`).

## Architecture

Two board objects built by factories, `board2d()` ([index.html:231](index.html:231))
and `board3d()` ([index.html:416](index.html:416)), each owning its own snake, `occ`
bitmap, food, direction, score, steps, and tour. `B` points at the active one; shared
UI state (`state`, `auto`, `speed`, `mode`) lives at module level. Boards expose
`reset`/`placeFood`/`autoDir`/`step`/`draw`/`tourPos` and never touch the DOM: `step()`
returns `'ok' | 'dead' | 'won'` and `stepOnce()` ([index.html:768](index.html:768))
maps that to the overlay transitions.

**Two representations of the snake, which must stay in sync.** `snake` is an array of
cells head-to-tail; `occ` is a `Uint8Array` for O(1) collision and food placement. In
both `step()` implementations the tail must be popped and its `occ` cleared *before*
the head is pushed — when the head moves onto the vacating tail cell the two share an
index, and the other order clears the cell the head just claimed.

**The autopilot is a Hamiltonian cycle with safe shortcuts.** Understand this before
changing it. A tour visiting every cell once is built per board, and `autoDir()`
([2D:284](index.html:284), [3D:485](index.html:485)) relies on one invariant:

> Every move steps *forward* along the tour, so the body's tour positions increase from
> tail to head and the snake always occupies the arc `[tail .. head]`. Every cell in the
> gap ahead of the head is therefore free, so jumping ahead `d` cells is safe for any
> `d` less than that gap — and `d = 1` is always available.

That last clause is why winning is a certainty rather than a heuristic. **Any change
that lets the snake move backward along the tour destroys the guarantee**, even where
it looks locally safe. Shortcuts are additionally capped to never overshoot the food,
and are disabled once the board is half full.

The 3D tour ([index.html:431](index.html:431)) is the flat 8×8 tour with each of its
cells expanded into a vertical column, traversed alternately up and down. Columns meet
at matching heights, and because `S*S = 64` is even the last column returns to `z = 0`
beside the first, so the cycle closes.

**Constraints that are easy to violate:**

- Grid graphs are bipartite, so a Hamiltonian cycle exists only when the cell count is
  even. The 2D construction additionally needs an even `ROWS`, and the 3D one an even
  `S*S`. An odd-celled board has no cycle at all and the guarantee cannot hold there.
- `align` counts down the moves needed to restore the invariant after a human scrambles
  the body off the tour. While non-zero the autopilot follows the tour strictly.
  `aligned()` ([index.html:909](index.html:909)) decides whether that countdown is
  needed; the flood-fill fallback in `autoDir` handles a blocked tour cell during
  recovery. This path is best-effort — the proof only covers autopilot from a fresh start.
- Autopilot scores never touch the persisted best (`bankBest`), and best is stored per
  mode under `snake.best.2d` / `snake.best.3d`.
- The winning move must clear `food` before returning `'won'`, or the eaten pellet stays
  rendered on top of the head in a full cube.

**3D rendering** ([index.html:576](index.html:576)) is a hand-rolled projection, no
libraries. Voxel corners and face normals are rotated once per frame and reused for
every cube (rotation is linear, and all voxels are axis-aligned, so the same three faces
face the camera). The body is sorted far-to-near so alpha stacks correctly; head and
food are drawn *after* that stack so a full cube can't bury them, and food gets
crosshair rails to place it in depth. `bodyAlpha` ([index.html:617](index.html:617))
thins as the cube fills — without it 512 stacked translucent voxels read as solid.

**The camera is driven by the game** ([index.html:687](index.html:687)) and is the
subtlest part of the file:

- It aims at a slow EMA of head positions, *not* at the head. At speed the head crosses
  the cube in under a second, so its bearing is noise — an earlier version tracked the
  head directly and kept it on the near side only half the time while the camera barely
  moved.
- Yaw sweeps **one direction only**, at a rate the game sets: a floor rate, plus a surge
  on every meal, plus a boost when the aim has moved ahead of the lens. Reversing or
  settling lets the camera lock onto a face, and a cube seen face-on stops reading as a
  cube.
- Pitch is clamped to keep the camera above the cube and never at eye level, for the
  same reason.
- **Manual play freezes the camera entirely.** Camera-relative steering
  ([index.html:879](index.html:879)) resolves keys against the current view, so a moving
  camera would rotate the control frame under the player's hands.

Camera-relative steering snaps the screen axes onto world axes via `camDirs()`
([index.html:734](index.html:734)), which is a pure function of the camera and is worth
testing directly rather than through keystrokes — key tests are confounded by the
no-180° rule, which refuses any turn that reverses the *committed* direction.

**Loop timing.** `SPEEDS` ([index.html:186](index.html:186)) is ms-per-step, except
`max: 0`, which bursts steps until `BURST_BUDGET_MS` of frame time is spent. Manual 2D
play uses a score-based ramp instead. The accumulator clamps its frame delta to 250ms so
an idled tab does not resume with a catch-up burst.

## Git

Push over SSH — remotes must be `git@github.com:...`. HTTPS has no stored credential on
this machine and fails with `could not read Username`. Git needs the real ssh-agent, so
run push/fetch with the sandbox disabled.
