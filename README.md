# blood-matrix

A continuous, fixed-grid Matrix rain terminal application and Omarchy/Hyprland screensaver written in [Blood](https://github.com/anomalyco/blood).

## Features

- **Fixed-grid highlight reveal** (modeled after ZMatrix): glyphs stay pinned to their `(col, row)` grid cell while the bright lead highlight sweeps downward; trail cells fade smoothly, mutate in place on staggered timers, and progressively decay.
- **Terminal-native mode (default)**: launching `blood-matrix` with no flags uses your terminal's native background (`Color.Default`) and ANSI 16-color palette so it adapts automatically to your active Omarchy terminal theme.
- **Screensaver & truecolor dark modes**: `--screensaver` (or `--scheme matrix`) switches to a solid dark/black background with a smooth 24-bit truecolor Matrix green ramp, cursor hiding, and automatic dismissal on keypress, mouse movement/click, or focus loss.
- **Flexible charsets**: defaults to half-width katakana (`katakana`), with presets for 2-cell-stride full-width katakana (`fullwidth`), Matrix Code NFI (`nfi`), ASCII (`ascii`), binary (`binary`), or any custom character string.
- **Built for future TUI config & plugins**: renders on `pkg/tui`'s layered `Canvas` (`paint_with_canvas` -> `commit` -> `flush`) so a future interactive `tui.Overlay` config menu can float directly over the live animation.

## Build & Test

```sh
blood check
blood lint
blood test
blood build -o blood-matrix
```

## Usage

```sh
# Terminal mode (native background + ANSI colors matching your terminal theme)
blood-matrix

# Terminal mode with solid black background + truecolor Matrix green
blood-matrix --scheme matrix

# Truecolor Matrix green on native/transparent terminal background
blood-matrix --scheme matrix --bg default

# Try different charsets & color schemes
blood-matrix --charset fullwidth --scheme matrix
blood-matrix --charset nfi --scheme matrix
blood-matrix --scheme amber --speed 15 --density 0.85
blood-matrix --head "#ffffff" --trail "#00ff88" --bg "#050a05"

# Direct screensaver mode in current terminal
blood-matrix --screensaver

# Multi-monitor fullscreen Hyprland/Omarchy screensaver launcher
blood-matrix-screensaver force
```

### Interactive Controls (Terminal Mode)

| Key | Action |
| --- | --- |
| `q`, `Esc`, `Ctrl+C` | Quit |
| `Space` | Pause / resume |
| `r` | Re-seed and reset streams |

## Omarchy Integration

- Binary & launcher symlinked into `~/.local/bin/blood-matrix` and `~/.local/bin/blood-matrix-screensaver`.
- Hyprland fullscreen/opaque window rules live in `~/.config/hypr/blood-matrix.lua` (loaded by `~/.config/hypr/hyprland.lua`).
- Omarchy's idle service is cloned to `~/.config/omarchy/plugins/<username>.idle/Service.qml` with the stock `omarchy-launch-screensaver` command commented out in place for easy rollback, and `~/.config/omarchy/extensions/omarchy-menu.jsonc` overrides `system.screensaver` with the original line commented above it.
