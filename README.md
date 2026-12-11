# dotfiles

Personal Arch Linux desktop and terminal configuration files managed across Wayland (`sway`) and X11 (`dwm` / `xmonad`) setups.

## What's Included

| Component | Path | Notes |
| :--- | :--- | :--- |
| **Window Managers** | `sway/`, `xmonad.hs` | Wayland tiling config (`sway`) and X11 `xmonad` config |
| **Status Bars** | `waybar/`, `.config/xmobar/` | Modular status bar layouts for Wayland and X11 |
| **Terminals** | `foot.ini`, `.config/kitty/` | GPU-accelerated & lightweight terminal configs |
| **Editor** | `.config/nvim/` | Neovim configuration |
| **Shell & Prompt** | `.bashrc`, `.config/starship.toml` | Bash aliases/exports and Starship prompt theme |
| **Audio** | `.config/pulse/`, `.config/volumeicon/` | PulseAudio and tray volume controls |

## Related Suckless Builds

Custom-patched C builds maintained in companion repositories:

- [`dwm`](https://github.com/ep0chzero/dwm) — Dynamic window manager
- [`st`](https://github.com/ep0chzero/st) — Simple terminal
- [`dmenu`](https://github.com/ep0chzero/dmenu) — Application launcher
- [`dwmblocks`](https://github.com/ep0chzero/dwmblocks) — Modular status bar

## License

[MIT](LICENSE)
