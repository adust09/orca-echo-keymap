# Keychron Orca echo keymap (JP)

Keymap snapshots for my Keychron Orca echo (JP version), exported from
[Keychron Launcher](https://launcher.keychron.com).

Managed separately from [dotfiles](https://github.com/adust09/dotfiles), which
keeps the HHKB-era host configs (`config/keyd/`). I am migrating my daily
driver from the HHKB to this board, and converging its keymap and keycaps
toward the ThinkPad layout I use on Omarchy.

## Repository layout

```
keymaps/YYYY-MM-DD[-note].json   # Keychron Launcher exports, newest = current
```

The keymap itself lives on the board; this repo is the backup and history.

## Workflow

1. Connect the board (wired or 2.4 GHz) and open Keychron Launcher in a
   Chromium-based browser.
2. Edit the keymap, then export the JSON.
3. Save it as `keymaps/YYYY-MM-DD[-note].json` and commit.

To restore, import the JSON from Launcher. The `MD5` field is computed by
Launcher — do not hand-edit exports.

## Snapshots

| File | Notes |
|------|-------|
| `keymaps/2026-12-19-win-key.json` | Current. Bottom-left vendor key (between Ctrl and Alt) → Win (`LGUI`) |
| `keymaps/2026-12-19-thumb-space.json` | Left-thumb 英数 + fn → Space ×3 (wide-spacebar feel); bottom-right corner → fn1 (`MO(1)`, 0x5221) |
| `keymaps/2026-12-18-jp.json` | Baseline JP export |

## Current state (2026-12-19 snapshot)

Layer 0, decoded from the export (`•` = vendor-specific code, authoritative
labels are in Launcher):

| Row | Left half | Center | Right half |
|-----|-----------|--------|------------|
| 0 | Esc Q W E R T | click click | Y U I O P - |
| 1 | Tab A S D F G | (trackball) | H J K L ; Enter |
| 2 | Shift Z X C V B | fn B | N M , . • • |
| 3 | Ctrl Win Alt Space Space Space | | Bksp かな • • fn1 |

- Layer 1 (fn): arrows on ESDF, tenkey block on the right columns,
  mouse clicks on U/J/K (middle/left/right).
- Layer 2: wireless/system keys (vendor codes). Layers 3-7: mostly transparent.
- Knobs: scroll wheel (layer 0-2) on the first encoder, volume on the others.
- The remaining JP thumb key uses a Mac keycode: かな = HID `LANG1`
  (英数/`LANG2` became Space in the 2026-12-19 snapshot).

## Linux host setup

The Mac thumb keycode arrives on Linux as `KEY_HANGEUL` (かな), i.e. keysym
`Hangul`. ibus-mozc ignores it by default, so bind かな as the input-source
toggle at the GNOME level:

```bash
gsettings set org.gnome.desktop.wm.keybindings switch-input-source "['Hangul', '<Control>space']"
```

With two input sources (`us+symbolic` + Mozc), かな toggles EN ⇄ JP.
Applied on the Kali host 2026-12-18.

The board now sends `leftmeta` (Win, bottom-left) on layer 0, so the host keyd
config (`leftmeta = layer(control)`, applied to all keyboards) turns it into a
Cmd-like Control layer: Win+C/V/X copy/paste/cut, same as the HHKB diamond. In
terminals use Ctrl+Shift+C/V (Win+C lands on SIGINT). Middle-click paste:
fn1+U. Exclude the Orca ids (`3434:048d`, `0fac:0ade`) from keyd's `[ids]` if
Win should instead act as plain Super.

## Direction

- [ ] Converge layer 0 toward the ThinkPad (Omarchy) layout: modifier row,
      arrow access, Fn position.
- [ ] Pick a keycap set to match.
- [x] Decide the 英数 (left thumb) role — replaced with Space (2026-12-19).
- [ ] Label the vendor-specific codes (`•`) from Launcher.
- [ ] Hangul-key binding for Hyprland when a host runs Omarchy.
