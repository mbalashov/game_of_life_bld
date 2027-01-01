# Game of Life — Blood

A port of John Conway's Game of Life cellular automaton to the
[Blood](https://github.com/anomalyco/blood) language.

The Game of Life is a cellular automaton devised by the British mathematician
John Conway in 1970. More info: https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life

One grid model (`grid.blood`) and one pattern library (`patterns.blood`, with a
`patterns.json` format compatible with the original tkinter implementation) — and two
interfaces:

- **TUI** (`app.blood`) — terminal interface: the grid as text, keyboard and mouse;
- **GUI** (`gui.blood`) — native window app on `pkg/ui`: a button toolbar, the grid
  and a pattern list.

## Running

You need a Blood toolchain (verified on v0.0.29) and Clang 16+.

```sh
blood test    # tests (85: model, patterns, TUI, GUI)
blood check   # static check
blood lint    # linter
```

The package has no `entry` value in `package.blood` — build the target explicitly:

```sh
# TUI (terminal)
blood build game_of_life.main -o ./life
./life                       # pattern library ./patterns.json
./life my_patterns.json      # custom path to the pattern file
./life --set spaceships      # add an alternative set at startup
./life --set all             # add every set found in ./sets/

# GUI (native window)
blood build game_of_life.gui.main -o ./life-gui
./life-gui
./life-gui --set all         # the same options as the TUI
```

### Pattern sets

`patterns.json` is the main library (30 patterns: gliders, guns, methuselahs,
oscillators, R-pentomino, Queen Bee, 23334M, …). Alternative sets live in
`sets/*.json` in the same format and are merged into the library at startup
with `--set NAME` (repeatable) or `--set all`:

| set | contents |
|---|---|
| `spaceships` | LWSS, HWSS, Copperhead, Dart, Loafer |
| `curios` | Garden of Eden (no predecessors), the "GAME OF LIFE" text, a puffer train |
| `giants` | Billiard Table, Breeder (Lobster), Cambrian Explosion — big; zoom out to 1–2 px to see them |

A missing or broken set file contributes nothing; the app still boots.

### Engine

`Grid.step` uses sparse neighbour counting: every living cell increments its
eight neighbours once in a hash map, then survivors and births are read from
the count table — one hash pass per generation, two to three times faster
than the old path, which recomputed each neighbourhood once per living
neighbour (72 set lookups per cell). `./life-bench` measures it: about
200–400 TPS on a ~12 000-cell random soup, depending on load. In the GUI
generations step on the frame loop's wake-ups and catch up on due
generations, so the real TPS no longer depends on how fast frames present;
`f` toggles frame-sync mode, where exactly one generation steps per frame.
The bench measures the engine alone.

### GUI renderer

`pkg/ui` draws the window through the GPU (wgpu-native + Vulkan). Building without
the renderer works (headless tests), but `./life-gui` then returns 2 with a message.
On Linux, opening a window needs two external components:

1. **wgpu-native v29** — unpack the release into `~/.local/wgpu-native` (you need
   `include/webgpu/*.h` and `lib/libwgpu_native.so`) and build through the Clang
   wrapper `~/.local/wgpu-native/bin/wgpu-clang`:

   ```sh
   #!/bin/sh
   prefix="$HOME/.local/wgpu-native"
   exec clang -DUI_LINUX_HAS_WGPU=1 -I"$prefix/include" -L"$prefix/lib" -Wl,-rpath,"$prefix/lib" "$@"
   ```

   ```sh
   BLOOD_CC="$HOME/.local/wgpu-native/bin/wgpu-clang" blood build game_of_life.gui.main -o ./life-gui
   ```

2. **Vulkan ICD** — any driver the loader can see. Without root: download a package
   (`vulkan-virtio` — Venus for Virtio-GPU, `vulkan-swrast` — the software lavapipe),
   unpack it into `~/.local/vulkan-root`, write absolute paths into
   `usr/share/vulkan/icd.d/*.json` and point the loader at them when running:

   ```sh
   VK_ICD_FILENAMES="$HOME/.local/vulkan-root/usr/share/vulkan/icd.d/lvp_icd.json" ./life-gui
   ```

## Files

| File | Role |
| --- | --- |
| `grid.blood` | model: `Cell`, `Offset`, `Grid` — B3/S23 rules, seed, patterns, stability detector |
| `patterns.blood` | pattern library: reading and writing `patterns.json` |
| `app.blood` | TUI: state, drawing, input handling, game loop, entry point |
| `gui.blood` | GUI: window state, drawing (`pkg/ui`), message handling, generation timer, entry point |
| `grid_tests.blood` | model tests (`Grid`, B3/S23 rules, stability) |
| `patterns_tests.blood` | `patterns.json` reading/writing tests |
| `app_tests.blood` | headless TUI-layer tests: events and drawn frames |
| `gui_tests.blood` | headless GUI-layer tests: `ui.Scene` + `ui.FakeShell` without a window |
| `patterns.json` | pattern library (GLIDER, GLIDER_GUN, BUNNIES, R_PENTOMINO, …) |
| `sets/*.json` | alternative pattern sets, merged with `--set` at startup |
| `bench.blood` | headless engine benchmark (`blood build game_of_life.bench.main -o ./life-bench`) |

## Controls

The TUI and the GUI share the same keys; in the GUI every action is also a button in
the top toolbar.

| Keys | Action |
| --- | --- |
| `space` | Start/Stop |
| `n` | next generation |
| `s` | seed (random seeding at the view center) |
| `p` | two-stage placement: the preview follows the mouse, LMB puts, RMB rotates, h/v mirror, esc cancels |
| `h` / `v` | mirror the placement preview horizontally / vertically |
| `i` | import a pattern from text |
| `P` | print the cells to `cells.txt` |
| `r` | reset |
| `c` | center the view |
| `+` / `-` | zoom in/out |
| PageUp / PageDown | generation speed (1..100 TPS; delay = 1000 / TPS ms) |
| `f` | toggle frame sync: one generation per frame instead of catch-up |
| `[` / `]` | select a pattern in the list |
| arrows / `hjkl` | move the cursor (TUI only) |
| `enter` | toggle the cell under the cursor (TUI only) |
| `,` / `.` | seed cell count −/+ |
| `<` / `>` | seed radius −/+ |
| `ctrl+t` | auto-stop on stability |
| `ctrl+s` | save the patterns to `patterns.json`; when sets were merged at startup it asks: `y` = all, `b` = base only |
| `ctrl+o` | load the patterns from `patterns.json` |
| `q` / `ctrl+c` / `esc` | quit |

Mouse (both versions): click — toggle a cell (only while the simulation is stopped),
drag — pan, wheel — zoom, click on the pattern panel — select a pattern.

Import (`i`) — a separate page/screen: the pattern name and its body. The body
is either an `O` grid (living cells as `O`) or RLE text in the conwaylife
format (`o`/`b` runs, `$` line breaks, `#` comments; RLE is tried first).
TUI: `Tab` switches fields, `enter` starts a new line, `backspace` edits,
paste from the clipboard works. GUI: two text fields; body lines are separated
by `;` (a pasted multi-line block is normalized to spaces and split on those
too). `ctrl+s` — add/replace and place, `esc` — cancel.

## Notes on rendering and behavior

- The TUI grid is drawn as text: living cells are `█`, the cursor is `▓`, the axes
  are `┊`/`┈`. The GUI grid fills the whole window next to the panels (`paint_rect`);
  a cell is 1..64 px (1 px floor, doubling zoom, 8 px at start); panning shifts the center in cells.
- `Print` writes the cell list to `cells.txt`: in a TUI/GUI app a stdout write
  would be lost on exit.
- The Save/Load buttons work completely (in the original tkinter version they did
  not: `save` required a path argument and there was no `load` handler).
- The generation rate is 10 TPS by default; PageUp/PageDown double/halve the
  requested TPS within 1..100 (100 TPS is the original Python rate). The stats
  line shows the real TPS: generations per second measured over a one-second
  window. The minimum tick delay is computed from the peak real TPS the engine
  achieved (delay = 1000 / peak TPS), so the speed limit reflects the machine;
  before the first measurement the floor is 10 ms.
- The stability detector works on the population delta history: a pattern with a
  constant population (a glider, for example) also stops on auto-stop.

## License

MIT — see [LICENSE](LICENSE). Russian version of this README:
[README_ru.md](README_ru.md).