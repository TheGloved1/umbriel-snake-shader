# Native Umbriel Snake Shader Plan

## Goal

Build a native Umbriel cursor-slot GLSL effect with a simple, stable, screen-space snake.

## Documentation rule

- [x] Every Umbriel API, shader uniform, slot behavior, coordinate assumption, and limitation used
  by the implementation must be checked against the relevant source documentation before it is
  treated as settled.
- [x] Record the source-documentation path or URL in the findings/verification log.

## Requirements

- [x] Native Umbriel GLSL only; the helper process must not be used or required.
- [x] Read the live cursor from Umbriel’s `umbriel_pointer` uniform.
- [x] Use the cursor slot with an explicit `radius = 0`, so the shader is rendered over the full output.
- [x] Keep the logical grid fixed to absolute output coordinates; cursor movement must not translate the grid.
- [x] Use 20×20 logical-pixel cells.
- [x] Draw five touching green cells with no gaps or deliberate spacing.
- [x] Grow by one segment when food is eaten, from the five-segment default up to 20 segments
  total (15 extra segments).
- [x] Store segment coordinates explicitly in compact feedback registers so growth and movement do
  not reconstruct state from incoming green pixels.
- [x] After reaching maximum length, travel straight off-screen, wait three seconds, then respawn
  from a random screen edge at the five-segment default length.
- [x] Select the nearest legal screen side for the maximum-length exit rather than choosing an
  arbitrary side.
- [x] Preserve the cursor idle counter and food target across the exiting, waiting, and edge-entry
  lifecycle; only renewed pointer motion resets idle mode.
- [x] Do not generate a replacement food target while the snake is off-screen; retain the existing
  target until the snake returns and resumes normal movement.
- [x] Keep the active red food pixel rendered during the off-screen exit and waiting interval.
- [x] Move exactly one cell every 100 ms.
- [x] Move only up, down, left, or right.
- [x] Occasionally choose a pseudo-random legal cardinal move without reversing into the neck or
  colliding with the body.
- [x] Chase the cursor’s quantized grid cell.
- [x] Never reverse directly into the neck or overlap the body; use a safe perpendicular turn when necessary.
- [x] Keep cursor-hit respawning as an explicit toggle, disabled by default; make a legal random
  move away when it reaches the cursor while respawning is off.
- [ ] Guarantee a respawn far from the current cursor when cursor-hit respawning is enabled.
- [x] Keep the respawn seed independent of the live cursor, so cursor motion cannot move the grid or spawn point.
- [ ] Avoid feedback artifacts: no full-screen state registers or scattered markers; any required
  timing sentinel must be one documented pixel and must not be green or occupy a snake cell.
- [x] Avoid target-dependent route restarts that make the whole snake jump when the cursor moves.
- [x] After 10 seconds without recent pointer motion, switch from cursor chasing to one red,
  randomly placed 20×20 food cell.
- [x] Chase the food with the same legal cardinal movement rules, choose a replacement after it is
  eaten, and clear food mode when pointer motion resumes.
- [x] Include the cursor effect in screen captures while keeping one authoritative live simulation;
  use Umbriel's `in_capture` composition path rather than excluding the snake from captures.
- [ ] Keep rendering after Umbriel’s cursor-timeout hide and switch to a random food target while
  the compositor cursor is hidden.
- [ ] If implemented as a separate screen effect, activate it only while the cursor effect is
  hidden; do not leave an always-on screen snake as a substitute.
- [x] Keep one authoritative snake simulation when capture inclusion is enabled; captures must
  reuse the live cursor effect rather than start a second capture-role simulation.
- [x] Store the five logical segment coordinates in explicit feedback state pixels and advance only
  that saved snake; incoming green pixels are never treated as game state.
- [x] Suppress a second same-frame cursor pass with the compact incoming marker signature.
- [ ] Remove a snake baked into arbitrarily scaled or compressed preview video; native GLSL has no
  window/source identity, and scanning all incoming pixels would reintroduce visible lag.
- [x] Keep the shader importable and compile-valid in Umbriel.

## Findings that constrain the design

- Umbriel’s cursor shader receives `umbriel_pointer`; the screen slot does not receive it.
- A standalone GLSL preset has no arbitrary mutable game-state storage, so the implementation uses
  Umbriel’s documented per-effect previous result as the snake state and a single timing sentinel.
- `radius = 0` is required explicitly because cursor-slot `uv` and `umbriel_size` otherwise describe a moving local effect box.
- Respawn state is retained through the same per-effect previous result; the deterministic time seed
  is used only to choose a stable random-looking spawn layout, never to translate the grid with the pointer.
- A truly random respawn explicitly far from the current cursor would require the spawn seed to depend on the cursor, which conflicts with a fixed absolute grid in a stateless shader. The rebuilt shader prioritizes stable screen-space spawning.
- Umbriel’s source documentation says `umbriel_sample_previous` is a per-effect, per-output feedback
  buffer and is allocated only when referenced; it is not a general mutable uniform/state store.
- The runtime audit showed that time-only route reconstruction changed the whole historical body when
  the cursor target changed. The per-effect feedback state now keeps the body stable while only the
  head chooses a new cardinal direction on a simulation step.
- Random movement is deliberately pseudo-random and step-seeded: an 18% roll may choose any legal
  cardinal direction, while the pointer remains excluded from that seed so cursor motion cannot
  perturb an already-rendered step.
- Idle food mode uses Umbriel’s pointer history age rather than only `umbriel_pointer_count`; the
  shader references `umbriel_pointer_history` so Umbriel actually retains and populates the motion
  samples. Recent motion resets the idle counter and clears the food target.
- Cursor-hit respawning is controlled by `RESPAWN_ON_CURSOR_HIT` and is currently `false`; the
  non-respawn path forces a legal random cardinal move at the target instead of freezing.
- A manual cursor-image hide can leave the cursor effect visible, but the configured timeout changes
  Umbriel’s `pointer_visible` state to false. The compositor then skips the cursor slot and damages
  its previous output, so a cursor GLSL function cannot render a food fallback after that point.
- The screen slot renders continuously but receives no `umbriel_pointer`; its feedback history is
  separate from the cursor slot. A true cursor-to-food handoff therefore needs an Umbriel compositor
  change (keep the cursor slot alive while hiding only the image, or expose pointer state/position to
  a persistent screen slot), not just a change to this imported GLSL file.
- A separate screen preset can be authored for the random-food snake, but stock Umbriel has no
  conditional selector or `pointer_visible` uniform that would activate it only when the cursor slot
  is hidden.
- With `[effects].in_capture = true`, the output-effect capture path keeps the cursor effect in the
  normal display composition and exposes that rendered output to screencopy/image-copy. This keeps
  the snake's authoritative feedback history in the live cursor slot. The role-1 history belongs to
  the unfiltered capture composition used when capture effects are excluded; it is not a second
  live snake under the active setting.
- The duplicate guard uses only the tiny marker signature for same-frame cursor-pass detection.
  Ten RGBA registers pack two normalized x/y segment coordinates each, and one lifecycle register
  stores normal/exiting/waiting state. Movement, collision checks, food placement, and rendering read those registers;
  no incoming green pixel can become a second controlled snake. A second pass adopts the first
  pass's saved registers and leaves it untouched.
- The position register domain includes a 20-cell margin around the output so the full body can be
  retained while crossing an edge. At maximum length, the lifecycle register switches to exiting,
  shifts the entire body in one legal direction until every segment is outside, waits 30 simulation
  steps, then creates a five-segment edge-entry layout.

## Source documentation used

- Umbriel user effect reference: `docs/user/effects.md`, especially the cursor-slot and shader-input
  sections.
- Umbriel feedback design: `docs/design/effects.md`, especially the `umbriel_sample_previous`
  history section.
- Umbriel implementation: `umbrielfx/render/fx_renderer/effect_shader.c` for injected uniforms and
  sampling helpers; `umbrielfx/types/scene/output_effects.c` for cursor-box geometry and pointer
  normalization.
- Umbriel render implementation/tests: `umbrielfx/types/scene/output_effects.c` and
  `umbrielfx/tests/effects.c` for hidden-pointer cleanup and screen/cursor ordering.
- Public source repository: https://github.com/noctalia-dev/umbriel

## Implementation sequence

1. Rebuild the shader with fixed screen-space cell math and direct cursor input.
2. Add deterministic cardinal movement at exactly 100 ms per simulated step.
3. Add occasional collision-safe pseudo-random movement alongside cursor chasing.
4. Add collision-safe body movement and stable seeded respawn reconstruction.
5. Add an explicit imported preset radius of zero.
6. Synchronize the imported shader, reload Umbriel, and validate compilation/configuration.

## Verification log

- Initial plan written: complete.
- Bottom-up native shader rewrite: complete.
- Imported shader synchronized and reloaded: complete.
- Umbriel compilation/config validation: passed.
- Documentation review added: source paths and repository URL recorded; coordinate/API verification
  completed against the user reference, design reference, shader injection source, and cursor-box
  implementation.
- Runtime screenshot audit: five cells render, but time-only body reconstruction fails the stable
  chase requirement when the cursor moves.
- Speed adjustment requested: changed the simulation interval from 250 ms to 100 ms; the feedback
  state design and grid size remain unchanged.
- Feedback-state runtime audit: the snake remains screen-space stable while the cursor moves and
  advances as a five-cell body using the active cursor preset.
- Random-movement update: added an 18% per-step legal-direction roll, filtered for bounds, body
  collision, and direct reversal; imported shader remains compile-valid.
- Cursor-timeout audit: manual `cursor-hide` kept the effect visible in a runtime capture, while
  the configured 10-second timeout removed it; native GLSL has no supported hidden-state handoff.
- Screen-effect feasibility audit: the source confirms screen renders before cursor, passes no pointer
  uniform, and has an independent feedback history; no shader-only hidden-cursor condition exists.
- Capture-duplication audit: the source shows that with `[effects].in_capture = true`, an output
  cursor effect is rendered in the normal display composition and the capture receives that
  already-rendered output; the unfiltered capture pass that uses role-1 feedback is selected when
  capture effects are excluded. The active setting is therefore restored to `true`, so the snake
  remains in captures while its simulation stays in the single live cursor history.
- Local-preview limitation audit: when a screen share or recording is opened as a window on the
  same desktop, its prior frames already contain a snake. Native GLSL receives only pixels plus
  the live pointer; it has no window/source identity or capture-role uniform, so it cannot safely
  erase that baked copy without also risking normal green desktop content. The one-state fix
  applies to Umbriel's own capture composition; recursive preview pixels remain a display/content
  duplication rather than a second shader instance.
- Idle-food implementation: added a 10-second no-recent-motion threshold, red food-cell state,
  replacement food spawning, and pointer-motion reset; Umbriel reports the synchronized shader as
  compiled and the user confirmed the behavior works.
- Cursor-hit respawn toggle: disabled respawn and added a stable hold-at-cursor path.
- Cursor-hit movement update: replaced the hold-at-cursor path with a forced legal random move when
  respawning is disabled.
- Capture-state ownership update: restored `[effects].in_capture = true` in the active animation
  config, cleared the temporary runtime override, and confirmed Umbriel reports the imported cursor
  preset compiled. The project now keeps the snake in captures without opting into a separate
  capture-role simulation.
- Duplicate-state overhaul: replaced previous-frame green-pixel reconstruction and the expensive
  incoming-screen scan with five explicit segment-coordinate registers. The compact marker remains
  the same-frame pass guard; the project and imported copy are byte-identical and Umbriel still
  reports `import.snake` compiled.
- Growth/exit update: expanded the state registers to a 20-segment cap, added food-driven length
  growth, maximum-length off-screen travel, a three-second waiting lifecycle, and random edge
  respawn at the default length. Created `snake-cursor.before-growth.glsl` and the matching imported
  backup before this rewrite; Umbriel reports the new shader compiled.
- Idle-lifecycle update: read and write idle/food state independently of the snake lifecycle, so
  exiting and re-entering preserves the cursor's idle progression and food target; pointer motion
  still clears both. Umbriel reports the synchronized shader compiled.
- Food-lifecycle correction: restricted new food generation to the normal on-screen mode, preventing
  an exit/wait interval from choosing a different target. The imported shader remains synchronized
  and compiled.
- Food-visibility correction: decoupled food painting from body painting, so the retained food stays
  visible while the snake body is hidden during the respawn wait. Umbriel validation and compilation
  still pass.
- Exit-direction update: replaced the random maximum-length exit direction with nearest-boundary
  selection, retaining reversal and body-collision safety. The imported shader remains synchronized
  and compiled.
