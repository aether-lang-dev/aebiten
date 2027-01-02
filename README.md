# Aebiten

**Aebiten** — a 2D game engine written in
[Aether](https://github.com/aether-lang-dev/aether), rendering through
[aether-ui](https://github.com/aether-lang-dev/aether-ui)'s canvas
(GTK4 / AppKit / Win32). Games are `.ae` programs: a fixed-60-TPS
`on_update`, a per-frame `on_draw` against a software-composited
framebuffer, sprite images with affine transforms, color matrices, blend
modes, paths, bitmap text, and audio. This branch is Aether end to end —
there is no Go on it, and no GPU dependency.

The engine's design and API lineage come from
[Ebitengine](https://ebitengine.org) ("Ebiten"), Hajime Hoshi's Go engine.
License: Apache 2.0, portions copyright Hajime Hoshi and The Ebiten
Authors — see [`NOTICE.md`](NOTICE.md). Architecture, status table, and
what is deliberately not carried over:
[`AE-MIGRATION.md`](AE-MIGRATION.md).

## The legacy Go branch

The complete, unmodified Go implementation lives on
[`legacy_golang`](https://github.com/paul-hammant/ebiten-ae/tree/legacy_golang),
which tracks upstream
[hajimehoshi/ebiten](https://github.com/hajimehoshi/ebiten). It is the
porting oracle: behaviour questions are settled by reading (or running)
the Go, and anything not yet in the status table is found there.

## How the branches diverge

The two branches are not mirror images, and the gaps are deliberate:

- **API shape.** This branch is idiomatic Aether, not a transliteration.
  The concepts and names carry over (GeoM, DrawImage, ColorM, DebugPrint,
  just-pressed input, fixed-TPS update), but where Go has interfaces and
  methods, Aether has handles plus the trailing-block builder DSL
  (`aebiten.game { }`, `core.draw { }`). Code does not port line-for-line
  between the branches; behaviour does.
- **Feature coverage.** Some upstream subsystems are deliberately absent
  here — Kage shaders, gamepad/touch/mobile/JS targets, TTF text so far —
  and some things exist only here (the software compositor itself); TTF
  text renders through aether-ui's `vg.font` rather than go-text. The
  authoritative list is the status table in
  [`AE-MIGRATION.md`](AE-MIGRATION.md).
- **Time.** `legacy_golang` follows upstream, which keeps moving; `main`
  forked at a fixed upstream commit and adopts later upstream changes
  case by case, not automatically (upstream's `ScreenSize` addition, for
  example, postdates the fork and is not yet ported). A behaviour
  difference against the *tip* of the Go branch may simply be an upstream
  change the port hasn't chosen to chase yet.

## Layout

- `aebiten/core.ae` — pure drawing core: GeoM, ColorScale, ColorM, blend
  table, Image + DrawImage/DrawTriangles, and the per-pixel loops.
  Headless, no ui dependency — the whole engine is Aether.
- `aebiten/png.ae` — PNG decoder (std.zlib inflate).
- `aebiten/util.ae` — ebitenutil: DebugPrint bitmap font (embedded), scaled text.
- `aebiten/vector.ae` — vector: primitives + scanline path fill.
- `aebiten/audio.ae` — audio players over std.audio.
- `aebiten/text.ae` — TrueType text into images (aether-ui's pure-Aether
  `vg.font` parser + the scanline rasterizer; `lib/vg` symlinks aether-ui's
  `deps/ae2d/vg`, where it lives, so headless `ae run` resolves it).
- `aebiten/module.ae` — the engine (`import aebiten`): game loop, input,
  window/canvas present.
- `examples/<name>/` — ported examples, one aeb node each
  (`examples/resources/` keeps the original assets).
- `tests/` — headless unit tests.

## Build & run

Install the released toolchain with the shared, version-pinned installer
(the same bootstrap used by selaenium):

```sh
curl -fsSL https://raw.githubusercontent.com/aether-lang-dev/aeb/main/get.sh \
  | AE_PIN=0.1060.0 AEB_REF=v0.356 sh
export PATH="$HOME/.local/bin:$PATH"
```

This ensures `ae` 0.1060.0 or newer and installs `aeb` v0.356 under
`~/.local` (`PREFIX` overrides it), using release binaries where available.
These bootstrap versions are separate from the project's minimum API floor.

aeb v0.327 was the first release whose `bldr` compiles under Aether 0.818 and
later; v0.333 carries the `@keep` declarations the 0.836-0.840 ownership rules
need (its own floor is 0.840.0), so v0.327 no longer builds on 0.841. Aether
0.914.0 and later refuse a `ptr` given to a `string` parameter (E0202), which
aeb's own sources of v0.335 and older do, so those no longer install on 0.931.0;
v0.347 does. aeb v0.354 is needed since aether-ui f0962363: its `ui_backend` turns the driver on with `define()`. Verified on 2027-01-02 with ae 0.1060.0 and aeb v0.356 (ae-x64, Linux x86_64, xvfb, aether-ui 672f4c4c; tracking-only, no source change; `./ci.sh` 0 failures), also on 2026-12-31 with ae 0.1055.0 and aeb v0.356 (macOS arm64, aether-ui 56928c93; tracking-only, no source change; the headless unit tests pass except `test_audio`, which was only compiled, and `aeb all.ae` builds the examples; no window was opened), also on 2026-12-31 with ae 0.1053.0 and aeb v0.356 (macOS arm64, aether-ui 56928c93; tracking-only, no source change; the headless unit tests pass except `test_audio`, which was only compiled, and `aeb all.ae` builds the examples; the snake driver smoke was not run), also on 2026-12-24 with ae 0.1023.0 and aeb v0.356 (macOS arm64, aether-ui a1830384; tracking-only, no source change; the headless unit tests pass except `test_audio`, which was only compiled, and `aeb all.ae` builds the examples; the snake driver smoke was not run), also on 2026-12-23 with ae 0.1020.0 and aeb v0.356 (macOS arm64, aether-ui 8809dc45; tracking-only, no source change; the headless unit tests pass except `test_audio`, which was only compiled, and `aeb all.ae` builds the examples; the snake driver smoke was not run), also on 2026-12-21 with ae 0.1010.0 and aeb v0.355 (ae-x64, Linux x86_64, xvfb, aether-ui f0962363; tracking, aeb from the release via get.sh; `./ci.sh` 0 failures), also on 2026-12-21 with ae 0.1010.0 and aeb v0.354 (ae-x64, Linux x86_64, xvfb, aether-ui f0962363; tracking, no source change; `./ci.sh` 0 failures), also on 2026-12-13 with ae 0.985.0 and aeb v0.353 (ae-x64, Linux x86_64, xvfb, aether-ui 3aa8ff60; tracking-only, no source change; `./ci.sh` 0 failures), also on 2026-12-12 with ae 0.984.0 and aeb v0.353 (ae-x64, Linux x86_64, xvfb, aether-ui 3aa8ff60; tracking-only, no source change; `./ci.sh` 0 failures), also on 2026-12-01 with ae 0.958.0 and aeb (ae-x64, Linux x86_64, xvfb; tracking-only, no source change; `./ci.sh` 0 failures), also on 2026-11-28 with ae 0.951.0 and aeb v0.347 (ae-x64, Linux x86_64, xvfb; tracking-only, no source change; `./ci.sh` 0 failures), also on 2026-11-28 with ae 0.949.0 and aeb (ae-x64, Linux x86_64, xvfb, aether-ui at its HEAD; tracking-only, no source change; `./ci.sh` 0 failures), also on 2026-11-25 with ae 0.946.0 and aeb v0.347 (cachyos, Linux x86_64, xvfb; tracking-only, no source change; `./ci.sh` 0 failures), also on 2026-11-25 with ae 0.945.0 and aeb v0.347 (cachyos, Linux x86_64, xvfb; tracking-only, no source change; `./ci.sh` 0 failures), also on 2026-11-25 with ae 0.944.0 and aeb v0.347 (cachyos, Linux x86_64, xvfb; tracking-only, no source change; `./ci.sh` 0 failures), on 2026-11-24 with ae 0.941.0 and aeb v0.347 (cachyos, Linux x86_64, xvfb; tracking-only, no source change), on 2026-11-23 with ae 0.939.0 and the aeb main of that day, on 2026-11-22 with ae 0.936.0 and 0.935.0 with the same (cachyos, Linux x86_64, xvfb), on 2026-11-21 with ae 0.933.0 and aeb v0.349 (and on
2026-11-20 with ae 0.931.0 and aeb v0.347): `./ci.sh` passes on Linux x86_64 (Ubuntu 22.04, xvfb) with no source
change; the code needed nothing newer than 0.841.0, so the Aether move is
tracking-only and the aeb move is the needed one. Earlier: 0.841.0 with aeb
v0.335 on macOS arm64 and Linux arm64.

```sh
aeb all.ae                    # build everything
aeb examples/snake            # or one example
./target/build/examples/snake/bin/snake

# tests (headless, from the repo root):
ae run tests/test_core.ae

./ci.sh                       # the whole gate: tests + builds + driver smoke
```

Needs a sibling `../aether-ui` checkout (or `AETHER_UI_ROOT`) at or after
commit `ad960a8` (`canvas_on_key_release` + `canvas_draw_image_scaled_ptr`),
and an aether toolchain with the inlined `std.mem` accessors (the post-0.578
build; aether#1733). The repo's `aether.toml` pins `-O2` — the pixel loops
need the optimizer to exploit the inlined accessors.

aether-ui's `vg` draws with [ae2d](https://github.com/aether-lang-dev/ae2d),
its git submodule `deps/ae2d`: run `git submodule update --init` in the
aether-ui checkout. Each example's `.build.ae` puts
`../aether-ui/deps/ae2d` on the module path.

## Writing a game

The surface is Aether's trailing-block builder DSL ("config IS code"):
the `game` block registers the loop, the `draw` block builds a DrawImage's
options — no handles threaded, no option objects created or freed by hand.

```aether
import aebiten
import aebiten.core

main() {
    aebiten.game("Title", 320, 240) {           // logical size; runs on block end
        window_scale(2.0)                       // optional window upscale
        update() callback |e: ptr| {            // 60 TPS fixed step
            if aebiten.is_key_just_pressed(e, aebiten.KEY_SPACE) == 1 { ... }
        }
        draw() callback |e: ptr, screen: ptr| { // per frame
            core.image_fill(screen, 0, 0, 0, 255)
            core.draw(screen, sprite) {         // options as a block
                translate(0.0 - 8.0, 0.0 - 8.0)
                rotate(theta)
                translate(x, y)
                linear()
                opacity(0.5)
            }
            aebiten.debug_print(e, screen, "FPS: ${aebiten.actual_fps(e)}")
        }
    }
}
```

The explicit-handle API (`game_new` / `on_update` / `on_draw` / `run`,
`opts_new` + `geom_*`) remains — six of the nine examples still use it;
snake, flappy, and rotate show the DSL form. One naming rule: inside
`aebiten.*` / `core.*` trailing blocks, bare names resolve to the module's
DSL setters before your file's functions — name your own tick/paint
functions something other than `update`/`draw` (the ports use
`step`/`render`).

Driver testing: run with `AETHER_UI_TEST_PORT=<port>` and use the standard
AetherUIDriver routes — `POST /canvas/1/key?name=Left`, `/keyup`, `/click`,
`/move`, `/release`, `GET /screenshot`, `POST /shutdown`. A driver-injected
key press must span an engine tick (sleep ~20ms between key and keyup).
