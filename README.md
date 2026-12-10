# Native Umbriel Snake Cursor

The active implementation is [snake-cursor.glsl](./snake-cursor.glsl), a native Umbriel cursor
shader. It uses Umbriel’s `umbriel_pointer` uniform directly, a fixed absolute 20×20-pixel grid,
five touching green segments by default, growth up to 20 segments, cardinal movement, occasional
legal random turns, and one grid-cell step every 100 ms. If the pointer has no recent motion for
10 seconds, it switches to chasing a random red 20×20 food cell; eating the food grows the snake
and creates a replacement, while pointer movement restores cursor chasing. Cursor-hit respawning is
disabled, so the snake makes a legal random move away when it reaches the cursor instead of freezing.

## Import

In Noctalia’s Umbriel Shaders plugin, import `snake-cursor.glsl` into the **cursor** slot. Keep the
cursor effect radius at `0` so the shader can paint the full output while still using the real
cursor uniform.

The shader is already synchronized to the active imported preset at:

```text
~/.config/umbriel/noctalia-shaders/imports/snake/shader.glsl
```

Umbriel currently reports the preset as compiled and the cursor slot as active.

## Native-shader limitation

Umbriel supplies the live cursor position, time, and a documented per-effect previous result to
GLSL. The shader uses that previous result to retain its five-cell state between 100 ms steps, while
time supplies a stable seed for a random-looking respawn layout. The spawn is therefore stable in
screen space, but a standalone shader cannot guarantee a respawn distance from the current cursor
without coupling the spawn to pointer movement. It does not use a helper process, libinput,
Xwayland pointer queries, or a full-screen state field.

The idle-food mode uses Umbriel’s cursor motion history and requires the cursor effect to remain
active. Keep the cursor hide timeout disabled if the snake should continue rendering while idle.

Capture inclusion is enabled. Umbriel uses the already-rendered live cursor pass for captures, so
the snake remains visible to screen shares and recordings while its feedback state stays owned by
the one live cursor effect. The shader stores explicit feedback coordinates for up to 20 segments;
food grows the default five-segment snake by one until the 15-segment growth allowance is used.
At maximum length it travels off-screen, waits three seconds, and re-enters from a random edge at
the default length. Incoming green pixels are never adopted as state, and a compact marker
suppresses a second same-frame cursor pass. Native GLSL still cannot remove a snake baked into
arbitrarily scaled or compressed preview video because it has no window/source identity for those
pixels. The cursor's idle timer and food target persist while the snake exits and re-enters; moving
the cursor still resets idle mode.

The pre-growth shader backup is [snake-cursor.before-growth.glsl](./snake-cursor.before-growth.glsl).

Umbriel’s cursor-timeout path stops rendering cursor effects entirely. A manual cursor-image hide
may leave the effect visible, but the compositor timeout removes it. A food fallback during that
state would require Umbriel to keep the cursor slot alive or expose pointer state to a persistent
screen effect; it cannot be added by this imported GLSL alone.

The obsolete helper artifacts are kept locally for rollback history but are excluded from this
repository; the active implementation is native GLSL only.
