# glyph config backup

Quickshell (glyph) + Hyprland + kitty config store. `~/.config/{hypr,kitty,quickshell,...}`
symlink into this repo's subfolders, so live edits land here. Pushed to
`origin/main` (github.com/olly-techie/rice-backup).

## System-level prerequisites (NOT in this repo)

These live on the machine, not in git — a fresh install needs them again:

- **Terminal: kitty** — `sudo dnf install kitty` (from the Hyprland COPR).
  ghostty was removed; kitty runs single-instance (`kitty -1`) with a hidden
  prewarm at Hyprland startup (see `hypr/hyprland/execs.lua`) for instant SUPER+Q.
- **Intel GPU monitoring** — `sudo dnf install intel-gpu-tools` (package
  `igt-gpu-tools`), then grant perf access to the binary:
  `sudo setcap cap_perfmon=ep /usr/bin/intel_gpu_top` (verify with `getcap`).
  `quickshell/glyph/services/SysStats.qml` uses `intel_gpu_top -J` to read real
  GPU busy % on i915 (HD 520), which exposes no `gpu_busy_percent` in sysfs.
  `perf_event_paranoid` stays at 2 — no global sysctl change needed.
- **Starship** — prompt arrow (`❯`) comes from
  `quickshell/glyph/term/starship.toml`; `~/.config/starship.toml` symlinks to it.
- **Fonts** — JetBrainsMono Nerd Font installed under `~/.local/share/fonts`;
  kitty's effective font is set by glyph's `Theme.apply()` writing
  `~/.config/demonshot/kitty.conf` (font family JetBrainsMono Nerd Font Mono,
  size 8.5 and opacity 0.93 come from `kitty/kitty.conf`).
- **Bluetooth** — `blueman-applet` launched at Hyprland start for passkey pairing.
- **Gaps** — live values are in `~/.config/demonshot/rules.json`
  (`gapsIn: 6`, `gapsOut: 14`); glyph's Quickshell applies them at runtime,
  overriding the Lua config.

## Live reload cheatsheet

- kitty config: `Ctrl+Shift+F5` or `pkill -USR1 -x kitty`
- glyph shell (picks up QML edits): restart `qs -p ~/.config/quickshell/glyph -d`
- fish config: `source ~/.config/fish/config.fish`
- zsh config: `source ~/.zshrc`
