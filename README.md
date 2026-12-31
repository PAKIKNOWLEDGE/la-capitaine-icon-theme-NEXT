# La Capitaine NEXT

An icon theme inspired by macOS and Material Design, using gradients, shadows and simple geometry. All icons are SVGs.

This is a personal fork of [keeferrourke/la-capitaine-icon-theme](https://github.com/keeferrourke/la-capitaine-icon-theme). Upstream has been inactive for years, so this fork only adds missing icons for its maintainer's daily apps and keeps the rest of the theme as-is.

## Preview

![New icons in La Capitaine NEXT](.product/new-icons.png)

![La Capitaine preview](https://raw.githubusercontent.com/PAKIKNOWLEDGE/la-capitaine-icon-theme-NEXT/master/.product/preview.png)

## Added icons in this fork

| Application | Main file | Symlink aliases |
| --- | --- | --- |
| WezTerm | `wezterm.svg` | `org.wezfurlong.wezterm.svg` |
| Zed | `zed.svg` | `dev.zed.Zed.svg` |
| Alacritty | `Alacritty.svg` | — |
| FlClash | `flclash.svg` | — |
| PeaZip | `peazip.svg` | — |
| GNOME Papers | `papers.svg` | `org.gnome.Papers.svg` |
| Flameshot | `flameshot.svg` | `org.flameshot.Flameshot.svg` |
| fcitx5 | `fcitx5.svg` | `fcitx.svg`, `org.fcitx.Fcitx5.svg` |
| fcitx5-configtool | `fcitx5-configtool.svg` | `fcitx-config.svg`, `org.fcitx.fcitx5-config-qt.svg` |
| greenclip | `greenclip.svg` | — |
| nitrogen | `nitrogen.svg` | — |
| Clash Verge / Clash Verge Rev | `clash-verge.svg` (official icon) | `clash-verge-rev.svg`, `io.github.clash-verge-rev.clash-verge-rev.svg` |
| GNOME Console | `org.gnome.Console.svg` | `kgx.svg` |
| btop++ | `btop.svg` | `btop++.svg` |
| GNOME Text Editor | `org.gnome.TextEditor.svg` | `gnome-text-editor.svg` |
| GNOME Loupe | `org.gnome.Loupe.svg` | `loupe.svg` |
| GNOME Showtime | `org.gnome.Showtime.svg` | `showtime.svg` |
| GNOME Decibels | `org.gnome.Decibels.svg` | `decibels.svg` |
| GNOME Snapshot | `org.gnome.Snapshot.svg` | `snapshot.svg` |
| GNOME Tour | `org.gnome.Tour.svg` | `gnome-tour.svg` |

All files live in `apps/scalable/`. Aliases are symlinks to the main file, using application desktop-entry icon names.

In addition to new artwork, a small set of desktop-entry alias symlinks was added so newer GNOME and Xfce apps resolve to existing icons: `org.xfce.thunar`, `org.xfce.ristretto`, `org.xfce.terminal`, `xfce4-terminal`, `org.gnome.Videos`, `gucharmap`, `gnome-tweaks`, `org.gnome.Connections`. All other icons are inherited from upstream unchanged.

## Installation

Install from this fork's git repository so the added icons are included. AUR and distribution packages are built from upstream and do **not** contain them.

```bash
mkdir -p ~/.local/share/icons
git clone https://github.com/PAKIKNOWLEDGE/la-capitaine-icon-theme-NEXT.git ~/.local/share/icons/la-capitaine-icon-theme-NEXT
```

(`~/.icons` also works as the install directory.) On NixOS, cloning into `~/.local/share/icons/` works directly, or symlink the clone there from a writable directory.

To update:

```bash
git -C ~/.local/share/icons/la-capitaine-icon-theme-NEXT pull
```

The theme's display name in `index.theme` is **La Capitaine NEXT**, so it appears separately from upstream **La Capitaine** in desktop appearance settings and can be selected alongside it without name collisions.

### Dark variants and desktop integration

The theme ships one set of icons. To switch folder/action/emblem/panel colors for dark or light themes, or to match distribution and desktop-environment icons, run the configuration script **from inside the cloned theme directory**:

```bash
cd ~/.local/share/icons/la-capitaine-icon-theme-NEXT
./configure
```

Note for NixOS: `configure` replaces symlinks inside the theme directory itself, so it must run in a writable clone (such as `~/.local/share/icons/...`), not inside a read-only `/nix/store` path.

## Reviewing new icons locally

New icons are drawn in a local `review/` directory before being moved into `apps/scalable/`. `review/` is ignored by `.gitignore` and is not distributed.

## License and credits

La Capitaine is originally by Keefer Rourke and contributors, based in large part on Numix Circle and El General GNOME (Antu).

- Artwork (including SVG icons) is licensed under **GPL-3.0-or-later**. The new original icons drawn for this fork follow that same artwork license. `clash-verge.svg` is the official icon from `clash-verge-rev` (GPL-3.0-only), which is GPL-compatible.
- Configuration scripts and other non-artwork files are licensed under the **MIT** license.

See `LICENSE` and `COPYING` for the full terms and `Credits.md` for upstream contributors.

Application names and logos referenced by icons (WezTerm, Zed, Alacritty, FlClash, Clash Verge, PeaZip, GNOME Papers, Flameshot, fcitx5, etc.) belong to their respective owners and are used only to identify those applications. Ferris-inspired artwork draws on Rust's CC0 Ferris mascot.
