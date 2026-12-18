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

## Current state (2026-12-18 snapshot)

Layer 0, decoded from the export (`•` = vendor-specific code, authoritative
labels are in Launcher):

| Row | Left half | Center | Right half |
|-----|-----------|--------|------------|
| 0 | Esc Q W E R T | click click | Y U I O P - |
| 1 | Tab A S D F G | (trackball) | H J K L ; Enter |
| 2 | Shift Z X C V B | fn B | N M , . • • |
| 3 | Ctrl • Alt 英数 fn Space | | Bksp かな • • • |

- Layer 1 (fn): arrows on ESDF, tenkey block on the right columns,
  mouse clicks on U/J/K (middle/left/right).
- Layer 2: wireless/system keys (vendor codes). Layers 3-7: mostly transparent.
- Knobs: scroll wheel (layer 0-2) on the first encoder, volume on the others.
- The JP thumb keys use Mac keycodes: 英数 = HID `LANG2`, かな = HID `LANG1`.

## Linux host setup

The Mac thumb keycodes arrive on Linux as `KEY_HANJA` (英数) and `KEY_HANGEUL`
(かな), i.e. keysyms `Hangul_Hanja` / `Hangul`. ibus-mozc ignores them by
default, so bind かな as the input-source toggle at the GNOME level:

```bash
gsettings set org.gnome.desktop.wm.keybindings switch-input-source "['Hangul', '<Control>space']"
```

With two input sources (`us+symbolic` + Mozc), かな toggles EN ⇄ JP.
英数 is currently unbound and reserved. Applied on the Kali host 2026-12-18.

No keyd rules exist for this board — the dotfiles keyd config only remaps
`leftmeta`, which the Orca echo does not send on layer 0.

## Direction

- [ ] Converge layer 0 toward the ThinkPad (Omarchy) layout: modifier row,
      arrow access, Fn position.
- [ ] Pick a keycap set to match.
- [ ] Decide the 英数 (left thumb) role.
- [ ] Label the vendor-specific codes (`•`) from Launcher.
- [ ] Hangul-key binding for Hyprland when a host runs Omarchy.
