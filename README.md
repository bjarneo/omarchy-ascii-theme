# ASCII

An Omarchy 4.5 theme built from ink, paper, and one amber phosphor.

Every glyph in every wallpaper, intro, and lock logo is printable 7-bit ASCII (0x20–0x7E), and each wallpaper carries exactly one amber element.

![preview](preview.png)

## Install

```bash
omarchy-theme-install https://github.com/bjarneo/omarchy-ascii-theme
```

You can also copy the folder to `~/.config/omarchy/themes/ascii`. Then pick it with `Super + Ctrl + Shift + Space`.

## What ships

| File | Purpose |
|---|---|
| `colors.toml` | The palette. Every generated config (terminals, Hyprland, Neovim via aether, VS Code, helix, fcitx5, …) comes from it. |
| `shell.*.toml` | Section overrides for the Omarchy shell: an opaque flat bar, hairline controls with amber focus, an amber gutter on the selected menu or launcher row, margin-note notifications (4px left rule), and a lock field that idles in paper, turns amber while you type, and red on error. |
| `btop.theme` | Quiet graphite box outlines. Graphs run from graphite to paper, and only the top of the range turns amber. |
| `backgrounds/` | `1-luna`, `2-contour`, `3-ridges`, `4-ascii-7`, `5-xxd`, `6-flow`, `7-cube`, `8-life`, `9-lorenz`, `10-flock`, `11-donut`, `12-hilbert`, `13-rain`, `14-cipher`, and `omarchy`, all 3840×2160 lossless WebP. |
| `backgrounds/intros/` | One 6s intro per background (2560×1440, H.264, 30fps). Cells scramble through random ASCII, lock in with a short phosphor flash, and land on the still. The `5-xxd` intro prints a hex dump top to bottom. Then the string `omarchy` in the dump locks to amber, one letter at a time. The `6-flow` intro grows each line along its path, from the center out. The amber line grows last. The `7-cube` intro spins the cube until it settles. Then the front edge draws in amber, top to bottom. The `8-life` intro steps a Conway Game of Life seed until still-life shapes settle. Then the 5-cell glider in open ink locks to amber. The `9-lorenz` intro traces orbits around both lobes to build the density cloud. Then a single amber arc draws across the bridge between the lobes. The `10-flock` intro steers 240 directional glyphs into a diagonal arc until they stop. Then the lead glyph ahead of the flock turns amber. The `11-donut` intro tumbles the torus on 2 axes until it settles. Then the amber ring draws around the tube. The `12-hilbert` intro traces the Order-5 Hilbert curve from start to end. Then 1 contiguous block along the curve lights in amber. The `13-rain` intro drops sparse graphite streams until they settle mid-air. One amber stream settles last. The `14-cipher` intro cycles 15 slots, locks the outer hex bytes inward, and locks `omarchy` in the center to amber left to right. |
| `unlock.png` | The Omarchy icon redrawn in `#` with a dotted shadow, for Plymouth and SDDM. |
| `preview.png`, `preview-unlock.png` | Previews for the theme picker and the boot screen. |

The palette and shell files are colour only. A theme installed from git therefore keeps all of it, while Omarchy generates any Lua and terminal configs from `colors.toml`.

## Palette

| Role | Hex |
|---|---|
| background | `#0d0d0c` |
| foreground | `#cfccc4` |
| bright_foreground | `#f4f1e8` |
| accent | `#f0a640` |
| selection | `#2b2a27` |
| muted | `#807d76` |

The ANSI yellow slot holds a muted amber, `#dea966`, so terminal output keeps the orange look. The other ANSI colours stay muted, for example `#d0786a` red, `#a3b07e` green and `#8ea3b8` blue. Diffs and syntax stay readable without breaking the monochrome feel.

## Recommended

A monospace font keeps the ASCII grid honest. The previews use JetBrainsMono Nerd Font, which is Omarchy's default.

## License

ASCII is released under the [MIT License](LICENSE).
