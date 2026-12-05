# NIRUX Theme: Jussi Salvia Nocturne

A NIRUX theme pack: the Jussi Salvia Nocturne colour palette (deep sage green, cream and a soft sage focus) and its matching wallpaper in 16:9 and 21:9.

**Status: beta** · Part of the [NIRUX](https://github.com/nirucon/nirux) suite · [MIT License](LICENSE) (artwork excepted)

![Jussi Salvia Nocturne](docs/screenshots/preview.jpg)

## About

Jussi Salvia Nocturne is an optional user theme for the NIRUX desktop. It contains one palette
and one wallpaper, plus a 21:9 version of the wallpaper for ultrawide screens. Once imported, every component that follows the shared NIRUX
theme picks it up: NIRUWM, NIRUBAR, NIRU Launcher, NIRUNOTIFY, NIRULOCK,
NIRUSCREENSAVER, NIRUSHOT, the NIRUPRES editor chrome, and NIRUFLOW, NIRUORG and
NIRUNOTE when they are set to **Follow NIRUX**. NIRUPRES slide themes stay
independent by design.

| Key | Value |
|---|---|
| Theme ID | `niru-jussi-salvia-nocturne` |
| Display name | **Niru Jussi Salvia Nocturne** |
| Background | `#0d1713` |
| Foreground | `#e4ddc7` |
| Muted | `#a2aa94` |
| Border | `#344438` |
| Focus | `#a8ba8c` |
| Wallpaper | `nirux-wallpaper-jussi-4k.png` (3840×2160) |
| Ultrawide wallpaper | `nirux-wallpaper-jussi-ultrawide-4k.png` (5120×2160) |

## Installation

NIRUX must be installed and `niructl` must be available (in `PATH`,
`~/.local/bin` or `~/.local/share/nirux/current/bin`). No root access is needed.

Get the pack, either as the `nirux-theme-jussi-VERSION.zip` asset from
[Releases](https://github.com/nirucon/nirux-theme-jussi/releases) (unzip it and enter
`package/`) or with Git:

```sh
git clone https://github.com/nirucon/nirux-theme-jussi
cd nirux-theme-jussi
./install.sh
```

`install.sh` runs `niructl theme-import`, which validates the theme and installs
the palette and the wallpaper into the standard per-user locations. To replace an
existing installation after a pack update:

```sh
./install.sh --replace
```

## Usage

Select the theme from **NIRU Theme Selector**, or from a terminal:

```sh
niructl theme niru-jussi-salvia-nocturne
```

| Path | Purpose |
|---|---|
| `~/.config/niruwm/themes/niru-jussi-salvia-nocturne.toml` | Imported palette |
| `~/.config/niruwm/themes/niru-jussi-salvia-nocturne.assets` | Record of the wallpaper this pack installed |
| `~/Pictures/Wallpapers/NIRU/nirux-wallpaper-jussi-4k.png` | Wallpaper (NIRUWM `wallpaper.theme_dir`, this is the default) |
| `~/Pictures/Wallpapers/NIRU/nirux-wallpaper-jussi-ultrawide-4k.png` | The 21:9 picture for an ultrawide screen |

## An ultrawide screen

The theme wallpaper is 16:9. On an ultrawide screen NIRUX shows it whole over a
blurred copy of itself. To use the 21:9 picture on that screen instead:

```sh
niructl wallpaper output list        # find the screen name, e.g. DP-2
niructl wallpaper output set DP-2 image ~/Pictures/Wallpapers/NIRU/nirux-wallpaper-jussi-ultrawide-4k.png
```

`niructl wallpaper output set DP-2 inherit` gives the screen back to the theme.

## Uninstall

```sh
./uninstall.sh
```

This runs `niructl theme-remove niru-jussi-salvia-nocturne`. Switch to another theme first: removing
the active theme is refused.

## Status, disclaimer and how it's made

**Status: beta.** The theme files are small and stable; they follow whatever NIRUX itself does, so they move with the suite.

NIRUX and every niru* project are made by me, Nicklas Rudolfsson
([@nirucon](https://github.com/nirucon)), for me. They are tailored to my own
needs, preferences and workflows, on my own machines. If they fit yours too,
that's a nice bonus.

- **Free and open source.** Anyone is free to use, study, change and share
  it under the [MIT License](LICENSE). The wallpaper artwork has its own
  terms; see [License](#license).
- **No guarantees.** There is no warranty of any kind. Use it at your own
  risk, read what you install and keep backups of anything that matters.
- **How it's made.** Some of these projects I built from scratch by hand. In
  more recent releases I have used Claude, Anthropic's AI, to do much of the
  heavy lifting under my direction: I decide what to build and how it should
  behave, and I test it on my own machines. It saves me a lot of time, and
  the result is quite OK.
- **Alpha, beta, dev, and maybe forever.** Most things here are alpha, beta
  or dev, and may stay that way. Maybe one day there will be a real stable
  release, but given how fast development moves, and how I am as a person,
  maybe never :)

| Label | Meaning |
|---|---|
| dev | Under active construction; may not build, install or work yet. |
| alpha | Works on my machines, but incomplete or rough; expect breaking changes. |
| beta | In daily use on my machines and mostly complete; rough edges remain. |

## License

The theme files and scripts are released under the MIT License, see
[LICENSE](LICENSE). Copyright (c) 2026 Nicklas Rudolfsson.

The wallpaper artwork in `wallpapers/` is © Nicklas Rudolfsson and is not covered
by the MIT License. It is provided for use with NIRUX under the same terms as
[nirux-wallpapers](https://github.com/nirucon/nirux-wallpapers): no separate
permission or licence for redistribution is granted unless stated explicitly.
