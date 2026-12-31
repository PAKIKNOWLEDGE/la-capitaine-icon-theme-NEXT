### What is this?
La Capitaine is an icon pack &mdash; designed to integrate with most
desktop environments. The set of icons takes inspiration from the latest
iterations of macOS and Google's Material Design through the use of
visually pleasing gradients, shadowing, and simple icon geometry.

Every image in this theme is a _scalable vector graphic_ so it will look
great at any size, on any screen. This fork adds a small set of missing
application icons (see below). To get those additions, clone this fork
instead of upstream and pull regularly:

```
cd ~/.icons
git clone https://github.com/PAKIKNOWLEDGE/la-capitaine-icon-theme-NEXT.git
```

The AUR and distribution packages below are built from upstream and do
not include this fork's added icons; install from the clone above for
this fork.

Alternatively, there are upstream
[AUR PKGBUILDs](https://aur.archlinux.org/packages/?K=la-capitaine-icon-theme)
available, so if you're on Arch Linux, simply run:

```
yay -S la-capitaine-icon-theme       # point releases
yay -S la-capitaine-icon-theme-git   # git master branch
```

Fedora and EPEL users can also install from the official repositories

```
sudo dnf install la-capitaine-icon-theme
```
<!--
Ubuntu
[PPA](https://launchpad.net/~dyatlov-igor/+archive/ubuntu/la-capitaine)
(maintained by [@igor-dyatlov](https://github.com/igor-dyatlov)):

```
sudo add-apt-repository ppa:dyatlov-igor/la-capitaine
sudo apt update
sudo apt install la-capitaine-icon-theme
```
-->

### Fork maintenance note
This fork is maintained for personal daily use. Upstream has not been updated
for several years, so only the following missing application icons were added;
no broader refresh of the existing icon set is claimed:

- WezTerm (`wezterm.svg` / `org.wezfurlong.wezterm.svg`)
- Zed (`zed.svg` / `dev.zed.Zed.svg`)
- Alacritty (`Alacritty.svg`)
- FlClash (`flclash.svg`)
- PeaZip (`peazip.svg`)
- GNOME Papers (`papers.svg` / `org.gnome.Papers.svg`)
- Flameshot (`flameshot.svg` / `org.flameshot.Flameshot.svg`)
- fcitx5 (`fcitx5.svg` / `org.fcitx.Fcitx5.svg`)
- fcitx5-configtool (`fcitx5-configtool.svg` / `fcitx.svg` / `org.fcitx.fcitx5-config-qt.svg`)
- greenclip (`greenclip.svg`)
- nitrogen (`nitrogen.svg`)

All other icons are inherited from upstream as-is. The `review/` directory is
local scratch space for reviewing new icons and is ignored by git.

### Configuration
La Capitaine comes with a configuration script which attempts to
determine your distribution and desktop environment. Using this
information, La Capitaine updates several system icons and icons used
for mime-types.

For best integration with your distro/desktop environment, please run
`./configure` and follow the prompts.

#### Use a dark GTK+ theme?
La Capitaine doesn't ship with two distinct variants, because I wanted
to keep the size of this project to a minimum.

You'll need to run the configuration script to tell La Capitaine to
update its directory structure to use the dark variant.

### Troubleshooting
If something does not work as expected with La Capitaine, take a look at
[`SUPPORT`](.github/SUPPORT.md). There you'll find the most common
traps, their solutions and known issues. Please read this doc before
submitting an issue.

### License
La Capitaine is fully free software that is dual-licensed under the MIT
and GPLv3 licenses.

Much of the artwork in La Capitaine is based on Numix Circle and El
General GNOME (now known as Antu), with significant additions and
changes. This art is to be treated as a GPLv3 licensed library.

The included configuration script is licensed under the permissive MIT
license.

See the `LICENSE` and `COPYING` files for more details.

### Donations
If you like this icon pack and want to support me, please consider donating via
[Paypal](https://paypal.me/keeferrourke) or [Pling](https://www.pling.com/p/1148695) :smile:

If you want to contribute to this project but can't make a monetary
donation, shoot me an email and we can sort something out.

Be sure to check out `Thanks.md` to see a list of significant donors and
contributors!

### Icon Requests and Issues
If there's an icon that's missing in this project, feel free to
[contact me](https://krourke.org/contact) or _open an issue_.

To make my life easier and to ensure that your requests are fullfilled
faster, I expect a particular format for any new issues. Please
[read the wiki](https://github.com/keeferrourke/la-capitaine-icon-theme/wiki/Submitting-New-Issues)
before opening an issue.

Community contributions are always welcome. Feel free to fork this
project and submit bug fixes, or to contribute new icons or icon
revisions. See [submitting pull requests](https://github.com/keeferrourke/la-capitaine-icon-theme/wiki/Submitting-Pull-Requests)
on the wiki.

### Roadmap
To-do:
 * Add alternative file-browser icons (requested a few times)
 * Add hardcode tray support

### Preview
![La Capitaine preview](.product/preview.png)
<!-- ![La Capitaine preview](https://cdn.rawgit.com/keeferrourke/la-capitaine-icon-theme/master/preview.svg) -->

<small>The GTK theme in this preview is
[X-Arc](https://gitlab.com/LinxGem33/X-Arc-White);</small>
