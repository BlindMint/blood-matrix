# blood-matrix

A continuous, fixed-grid Matrix rain terminal application and Hyprland/Omarchy screensaver written in [Blood](https://github.com/anomalyco/blood).

## Features

- **Fixed-grid highlight reveal** (modeled after ZMatrix): glyphs stay pinned to their `(col, row)` grid cell while the bright lead highlight sweeps downward; trail cells fade smoothly, mutate in place on staggered timers, and progressively decay.
- **Terminal-native mode (default)**: launching `blood-matrix` with no flags uses your terminal's native background (`Color.Default`) and adapts automatically to your active terminal/Omarchy theme via OSC 4 / OSC 11 queries (and `$XDG_STATE_HOME/omarchy/current/theme/colors.toml` when present), preserving terminal transparency and smooth background-blended fading.
- **Screensaver & truecolor dark modes**: `--screensaver` (or `--scheme matrix`) switches to a solid dark/black background with a smooth 24-bit truecolor Matrix green ramp, cursor hiding, and automatic dismissal on keypress, mouse click/scroll, mouse movement, or focus loss.
- **Smooth live resize**: expanding a terminal window seamlessly keeps existing streams running while spawning new streams in the newly opened space.
- **Flexible charsets**: defaults to half-width katakana (`katakana`), with presets for 2-cell-stride full-width katakana (`fullwidth`), Matrix Code NFI (`nfi`), ASCII (`ascii`), binary (`binary`), or any custom character string.
- **Modular architecture for future TUI config & effects**: renders on `pkg/tui`'s layered `Canvas` (`paint_with_canvas` -> `commit` -> `flush`) so a future interactive `tui.Overlay` config menu can float directly over live animation.

## Build & Test

Requires the [Blood](https://github.com/anomalyco/blood) toolchain (`0.0.26`).

```sh
blood check
blood lint
blood test
blood build -o blood-matrix
```

## Usage

```sh
# Terminal mode (native background + theme-adaptive colors)
blood-matrix

# Terminal mode with solid black background + truecolor Matrix green
blood-matrix --scheme matrix

# Truecolor Matrix green on native/transparent terminal background
blood-matrix --scheme matrix --bg default

# End-of-stream faux-transparency fade & ZMatrix-style trail cleanup
blood-matrix --scheme matrix --fade 0.90 --fade-start 0.65 \
  --decay 0.60 --decay-start 0.30 --decay-span 0.85

# Try different charsets, variation, and color schemes
blood-matrix --charset fullwidth --scheme matrix
blood-matrix --charset nfi --scheme matrix
blood-matrix --scheme amber --speed 16 --speed-var 0.70 --length 50 --length-var 0.05
blood-matrix --head "#ffffff" --trail "#00ff88" --bg "#050a05"

# Direct screensaver mode in current terminal
blood-matrix --screensaver

# Multi-monitor fullscreen Hyprland/Omarchy screensaver launcher
blood-matrix-screensaver force
blood-matrix-screensaver force --font-family "Matrix Code NFI" --font-size 14 -- --charset nfi
```

Run `blood-matrix --help` or `blood-matrix-screensaver --help` for the complete list of flags and defaults.

### Interactive Controls (Terminal Mode)

| Key | Action |
| --- | --- |
| `q`, `Esc`, `Ctrl+C` | Quit |
| `Space` | Pause / resume |
| `r` | Re-seed and reset streams |

## Hyprland / Omarchy Integration

1. **Install binary and launcher on `PATH`** (from your checkout):
   ```sh
   ln -sfn "$PWD/blood-matrix" "$HOME/.local/bin/blood-matrix"
   ln -sfn "$PWD/scripts/blood-matrix-screensaver" "$HOME/.local/bin/blood-matrix-screensaver"
   ```
2. **Add Hyprland fullscreen window rules** (e.g. `~/.config/hypr/blood-matrix.lua`, required from `~/.config/hypr/hyprland.lua`):
   ```lua
   o.window("^org\\.blood-matrix\\.screensaver(\\..+)?$", {
     float = true,
     fullscreen = true,
     opacity = "1 1",
     opaque = true,
     animation = "fade",
     tag = "-default-opacity",
   })

   for _, mon in ipairs(hl.get_monitors()) do
     local escaped = mon.name:gsub("([%-%.%+%[%]%(%)%$%^%%%?%*])", "\\%1")
     o.window("^org\\.blood-matrix\\.screensaver\\." .. escaped .. "$", {
       monitor = mon.name,
     })
   end
   ```
3. **Wire into Omarchy idle & menu** (update-safe, without modifying `/usr/share/omarchy/`):
   - Run `omarchy plugin clone omarchy.idle` to create `~/.config/omarchy/plugins/<username>.idle/Service.qml`, then replace `omarchy-launch-screensaver` with `blood-matrix-screensaver` and the stop command with `["blood-matrix-screensaver", "--stop"]`.
   - Optionally override `"system.screensaver"` in `~/.config/omarchy/extensions/omarchy-menu.jsonc` to run `"blood-matrix-screensaver force"`.
