# KiroTux — one ISO per desktop

KiroTux gives each desktop its own ISO, built on the same Arch base and the same
tools as Kiro, with its own installer and a premium settings app. It started
with Wayland desktops only; since then XFCE, Cinnamon, Plasma, GNOME, MATE and the X11
tiling window managers joined. Ask which edition the user runs: some are X11,
some are Wayland (see the table).

Home page: https://kiroproject.be/kirotux.html

## What it is

- **Same base as Kiro**: pure Arch underneath, the same kernels and the same
  ArchLinux Tweak Tool. If you know Kiro, you know your way around.
- **One ISO per desktop**: each edition is its own ISO for one desktop, Wayland
  or X11, tested as a whole.
- **Its own Calamares installer**, built for the KiroTux ISOs (steps across
  the top), not a copy of the Kiro installer.
- **A leaner app set**: untick the apps you don't need in the installer.
- **A premium settings app per edition** (for Hyprland, Niri, Wayfire,
  XFCE, Cinnamon, Plasma, GNOME and MATE, and KiroTux Premium for the X11 tiling window
  managers), opened with `Ctrl` + `Alt` + `H`. It changes the whole look in one
  click; the Hyprland, Niri and Wayfire apps also cover
  windows, displays (a wrong display setting reverts after 15 seconds),
  presets with undo, keyboard/mouse/touchpad, startup apps, power, night light
  and keys, without editing config files. Every page is described on the
  [Premium Settings App wiki page](https://github.com/kirodubes/kiro-discussions/wiki/Premium-Settings-App).

## The editions

| # | Edition | Desktop | Page |
|---|---------|--------------------|------|
| 1 | Hyprland DMS | Hyprland + DankMaterialShell (Material 3, colours follow the wallpaper) | https://kiroproject.be/kirotux-hyprland-dms.html |
| 2 | Niri DMS | Niri (scrolling tiling) + DankMaterialShell | https://kiroproject.be/kirotux-niri-dms.html |
| 3 | Hyprland Noctalia | Hyprland + Noctalia (bar, launcher, control center, dock; light or dark) | https://kiroproject.be/kirotux-hyprland-noctalia.html |
| 4 | Niri Noctalia | Niri + Noctalia | https://kiroproject.be/kirotux-niri-noctalia.html |
| 5 | Wayfire | Wayfire with 3D effects (cube, expo, wobbly windows, blur) | https://kiroproject.be/kirotux-wayfire.html |
| 6 | Hyprland impasto | Hyprland + impasto (island bar, desktop widgets, liquid-glass look) | https://kiroproject.be/kirotux-hyprland-impasto.html |
| 7 | Hyprland Caelestia | Hyprland + Caelestia (side bar, dashboard, panels sliding in from the edges) | https://kiroproject.be/kirotux-hyprland-caelestia.html |
| 8 | XFCE | XFCE, X11 | https://kiroproject.be/kirotux-xfce.html |
| 9 | Awesome | Awesome tiling window manager, X11 | https://kiroproject.be/kirotux-awesome.html |
| 10 | Bspwm | Bspwm tiling window manager, X11 | https://kiroproject.be/kirotux-bspwm.html |
| 11 | Qtile | Qtile, set up in one Python file, X11 | https://kiroproject.be/kirotux-qtile.html |
| 12 | i3 | i3 tiling window manager, X11 | https://kiroproject.be/kirotux-i3.html |
| 13 | Leftwm | Leftwm, written in Rust, X11 | https://kiroproject.be/kirotux-leftwm.html |
| 14 | Ohmychadwm | Kiro's own tiling desktop, built on chadwm and dwm, X11 | https://kiroproject.be/kirotux-ohmychadwm.html |
| 15 | Chadwm | Chadwm, dwm with a modern bar, X11 | https://kiroproject.be/kirotux-chadwm.html |
| 16 | Dusk | Dusk, a dwm fork set up in one text file, X11 | https://kiroproject.be/kirotux-dusk.html |
| 17 | Herbstluftwm | Herbstluftwm, the screen cut into frames, X11 | https://kiroproject.be/kirotux-herbstluftwm.html |
| 18 | Xmonad | Xmonad, arranges the windows for you, X11 | https://kiroproject.be/kirotux-xmonad.html |
| 19 | Cinnamon | Cinnamon with its own apps, X11 and Wayland sessions | https://kiroproject.be/kirotux-cinnamon.html |
| 20 | Plasma | KDE Plasma with KDE's own apps, Wayland | https://kiroproject.be/kirotux-plasma.html |
| 21 | GNOME | GNOME with its own apps, six desktop layouts, Wayland | https://kiroproject.be/kirotux-gnome.html |
| 22 | MATE | MATE with its own apps, nine layouts for bars and dock, X11 | https://kiroproject.be/kirotux-mate.html |

Editions 1 to 7 are Wayland.

New editions are announced on YouTube, Patreon and Ko-fi first. The overview
page always has the current list and ISO versions — point users there rather
than quoting a version number.

## How to get it: donations

KiroTux works with **donations**: there is no fixed price, but a minimum
donation is needed. Each edition is its own donation on Ko-fi, linked from the
"Get the ISO" button on its page. A donor gets that edition's ISO and its
premium settings app, plus every update of the app and every new ISO of that
edition. Never quote an amount — the minimum is shown on the edition's Ko-fi
page.

Write "donate" and "donation", never "buy", "sell" or "price".

## Updates: KiroTux Drive

The donation comes with a shared download folder holding the newest ISO and
premium app of the edition. **KiroTux Drive**, on every KiroTux edition, mounts
that folder in the home folder (`~/GoogleDrive`): sign in once with Google,
paste the folder link. Access is read-only. Once a day it checks the folder and
a notification says when a new ISO or premium app is there. Video: KIROTUX 012
(KiroTux Drive) — https://www.youtube.com/watch?v=CcOuBbnir_Y. Updating steps:
https://github.com/kirodubes/kiro-discussions/wiki/Updating

## Wayland without KiroTux

On a normal Kiro install you can also add a Wayland desktop: ArchLinux Tweak
Tool installs the Kiro Wayland desktop packages (Hyprland, Niri, Sway, Wayfire
and more). See [wayland.md](./wayland.md). The difference: KiroTux is a complete,
tested ISO for that one desktop with its own installer and premium settings app; the ATT
route adds a Wayland session to an X11-first Kiro system.

## Kiro Atelier

Kiro Atelier is a separate new app: it turns photos and wallpapers into
paintings (impasto, watercolour, gouache, pastel, woodblock, linocut, charcoal
and more) on your own computer, in 4K. It needs an NVIDIA graphics card; the
free **KA Check** tells you first whether your PC can run it. Details:
https://kiroproject.be/kiro-atelier.html

## Support

KiroTux questions go to the same place as Kiro questions: the Kiro GitHub
Discussions board (https://github.com/kirodubes/kiro-discussions/discussions).
Ask which edition and ISO version the user runs.
