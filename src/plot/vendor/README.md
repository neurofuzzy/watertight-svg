# Vendored: nib (AxiDraw/EBB control)

Source: https://github.com/jheuer/nib @ `507939ff692787a51a379eb63622460f91686536`
License: MIT © 2026 Jeff Heuer (see `LICENSE`)

## Why vendored rather than depended on

nib declares `prepublishOnly`, not `prepare`, and commits no `dist/`. npm runs
`prepare` for git dependencies, so `npm i github:jheuer/nib` installs a package
with no build output; making it work would require Bun in the install path and
in CI. The npm name `nib` belongs to an unrelated Stylus package, so there is no
registry version to install either.

Copying the browser-reachable subset avoids all of that and keeps the parts that
are expensive to re-derive — the EBB protocol encoding and the motion planner —
byte-identical to upstream.

## What was taken

~2,900 lines of nib's 12,600. Kept: `ebb.ts` (session/stroke execution),
`ebb-protocol.ts` (command encoding), `planner.ts` (trapezoid + junction
velocity), `web-serial.ts`, `transport.ts`, `interface.ts`, `types.ts`,
`stroke.ts`, `reorder.ts`, `job.ts`, `envelope.ts`.

Dropped: the CLI, TUI, TOML config, Node `serialport` transport, Hershey text,
SVG parsing (`svgson`/`svg-pathdata`), and preview rendering.

## Deliberate divergences from upstream

Keep this list current — it is the diff to reapply when re-syncing.

1. **Flat directory.** Upstream splits `src/core/` and `src/backends/`; imports
   were rewritten from `../core/x.ts` / `../backends/x.ts` to `./x.ts`.

2. **`events.ts` rewritten.** Upstream extends Node's `EventEmitter` via a bare
   `import { EventEmitter } from 'events'` — the one Node dependency reachable
   from nib's browser entry point. Reimplemented with the same typed surface and
   no imports. The job/layer events were dropped with the job runner.

3. **`moves.ts` added.** Holds the `PlannerMove` interface, extracted from
   `backends/svg-to-moves.ts` so we don't pull in the SVG parser for one type.

4. **`geom.ts` reduced.** Only `simplifyPolyline` + `maxPerpendicular`, which
   `stroke.ts::simplifyMoves` needs. Upstream's other 380 lines are geometry
   primitives we don't use.

5. **`ebb.ts`: `runJob` / `runJobEbb` / `EbbPlotOptions` removed.** Those are the
   SVG-string and Node-auto-detect entry points. We enter at `runStrokes`.

6. **`ebb.ts`: `waitForMotorsIdle` removed.** Dead code upstream too — it only
   went unnoticed because nib's tsconfig omits `noUnusedLocals`.

7. **`ebb.ts`: `stderrWrite` routes to `console.debug`** instead of
   `process.stderr`.

8. **`ebb.ts`: `home()` uses LM when available.** Upstream always used SM,
   commented as "a fail-safe return that doesn't need the extra speed". SM has
   no acceleration ramp so it is capped at `SPEED_PENUP_MAX_MMS` (13mm/s) —
   crossing an A3 sheet took ~30s, which reads as a hang in a GUI. It now plans
   a trapezoid at pen-up speed (up to 100mm/s) when the firmware supports LM and
   a profile is known, falling back to SM otherwise. Requires the new
   `activeProfile` field, set wherever a profile enters the backend
   (`runMoves`, `configureSession`).

9. **`ebb.ts`: added a public `commands` getter** exposing the `EbbCommands`
   instance, so the UI can read the raw `V` response. Needed because
   `connect()` swallows a failed version query and `firmwareVersion()` returns
   `[0,0,0]` on an unparseable reply — without the raw string, "no LM" is
   ambiguous between old firmware, a malformed answer, and a silent board.
   Upstream had no need: its CLI printed the version at connect time.

10. **`ebb.ts`: `runMoves` waits the full settle window after a pen lift.**
    Upstream sent SP, then slept only the part of `servoRaise + penDelayUp` not
    covered by the upcoming travel, on the reasoning that a long travel leaves
    the pen up "before the arm arrives". But the arm starts moving immediately,
    so the nib is still touching for the first part of the move and drags a line
    out of the stroke — precisely what `penDelayUp` exists to prevent. nib's own
    `plotLiveStroke` already waits properly; only the batch path took the
    shortcut. Removed `ACCEL_MAX_MMS2` from the imports with the dead
    `travelLowerBoundMs` maths.

Items 11–16 were first made in trixelart's copy of this directory
(`src/lib/plot/vendor/`, where they are its divergences 1–6) and ported back
here. Both copies now carry the same sixteen. They fix bugs that are nib's own,
and are proposed upstream as jheuer/nib#1 (reply stream: 14, 15), #2 (step
lattice: 12), #3 (homing: 11, 13) and #4 (pen lift: 16). If those merge, a re-sync from upstream
drops them from this list.

11. **`ebb.ts`: settle before the return home.** After a pass's final pen-up it
    waits `pen_delay_up` plus 500 ms (`FINAL_LIFT_SETTLE_MS`). Without it the arm
    left while the pen was still rising.

12. **`ebb.ts`: every target snapped to the step lattice** (`snapToSteps`, in
    `runMoves`, `plotLiveStroke` and `moveTo`). Upstream converted each move to
    whole steps on its own and kept the exact millimetres as the position, so
    every move lost up to half a step per axis. Over one colour pass of a
    letter-size plot the arm ended 0.25 mm from where it was tracked, mostly in
    one direction. The return home went back by the tracked position, so each
    pass started further off: 0.25, 0.48 and 0.50 mm after three passes of
    pinwheel. Colours did not register.

13. **`ebb.ts`: return to the origin by the firmware's step count**
    (`returnToOrigin`: QS, then an accelerated LM back). Used by `home()` and by
    `homeMachine()`. It is exact even after a Stop, and it moves at pen-up speed
    instead of HM's fixed crawl. HM goes to the same place, the step-counter
    zero where the motors were enabled, and is now only the fallback.
    `homeMachine` takes an optional profile so it can plan the LM move before
    any plot has run.

14. **`ebb-protocol.ts`: QS consumes its own trailing `OK`, and QM recovers from
    a stray `OK` by reading the next line instead of sending a second QM.** The
    transport queues every line, so upstream's "sleep 200 ms to drain" drained
    nothing. HM took QS's `OK` as its reply, and every command after it read the
    reply to the one before. The first plot after Home machine then died on
    `LM rejected: QM,1,1,1,1`.

15. **`ebb-protocol.ts`: `emergencyStop` reads its reply, and `resync()` runs at the
    start of `homeMachine` and of `runMoves`.** ES answers with two lines, and
    upstream sent it without reading either. A read that times out also leaves
    its late reply queued. Either one shifts every later reply by one line. After a
    Stop, Home machine failed on `QS: expected OK after "QM,0,0,0,0", got
    "16861,6769"`. `resync` sends `V` (listening first), discards lines up to its
    reply, which is recognisable, then drains for 60 ms. `V` does not touch motion,
    so it is safe at any time.

16. **`ebb-protocol.ts`: `SP,1` raises the pen and `SP,0` lowers it.** Upstream
    had them swapped (EBB docs: `SP,1` → Servo_Min, the `SC,4` pen-up position;
    `SP,0` → Servo_Max, `SC,5`). Each SP is followed by an S2 to the right raw
    position, so the pen always ended where it should, which is why plots
    looked right. But both commands are queued and SP holds the queue for its
    duration, so every lift kept the pen down 75 ms longer and started rising
    only as the travel set off (a drag off the end of each stroke, plain on
    short isolated strokes), every drop started falling only as the stroke did
    (its start drawn in the air), and the lift at the start and end of a pass
    dipped a raised pen onto the paper. Upstream's comments blame "an EBB 2.8.1
    bug where SP,0 is ignored"; that was this. Confirmed on an AxiDraw.

The planner is unmodified, and so is the command encoding apart from item 16's
SP values. Items 14 and 15 change only how replies are read.

## Known upstream behaviour worth remembering

Not bugs to fix here, but things the UI has to work around:

- **Software position is stale after an abort.** `runStroke` writes
  `currentX/currentY` only after a stroke completes and returns early on abort,
  while `safeAbort` issues an emergency stop that halts the arm mid-motion. So
  after a stopped plot the tracked position is the end of the last *completed*
  stroke and the arm is elsewhere. Any relative move from there — including
  `home()` — goes to the wrong place. This is why `PlotSession` exposes only
  `homeMachine()` (HM), which is absolute; there is deliberately no wrapper for
  the relative `home()`. (Since item 13, `home()` returns by the firmware's
  step count whenever the board supports QS, so it is right after an abort
  too; `homeMachine()` stays the one exposed path.)

- **`progress` fires per stroke, valued over the *simplified* move list.**
  `simplifyMoves` rewrites the move array inside `runMoves` before any event
  fires, so `fraction × moves.length` cannot be mapped back to caller geometry.
  Stroke ordinal (via `pen:down`) survives simplification; move index does not.

- **`progress`'s ETA argument is hardcoded `0`.** There is no time estimate.
