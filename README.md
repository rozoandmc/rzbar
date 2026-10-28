# rzbar

The simple, yet powerful, status bar for X11, built for
[rzwm](https://codeberg.org/rozodru/rzwm).

`rzbar` is a fork of [sxbar](https://github.com/uint23/sxbar). In addition to
the usual status modules it highlights the active workspace on **every**
monitor. rzwm keeps a separate workspace per monitor and publishes the
workspace shown on each monitor through the `_RZWM_CURRENT_DESKTOPS` root
property, which `rzbar` reads once per bar instead of sharing the focused
monitor's workspace with every display.

## Features

* One bar per monitor, positioned top, bottom, left or right.
* Per-monitor active workspace highlighting.
* Workspace labels from `_NET_DESKTOP_NAMES` or from the configuration file.
* Status modules driven by shell commands with individual refresh intervals.
* Xft font rendering, UTF-8 labels, borders and padding.

## Dependencies

* libX11
* libXinerama
* libXft
* fontconfig and freetype

## Building

```sh
make
sudo make install
```

`make install` installs the binary to `/usr/local/bin/rzbar`, the man page to
`/usr/local/share/man/man1/rzbar.1` and the example configuration to
`/usr/local/share/rzbarc`.

## Configuration

`rzbar` reads the first configuration file it finds:

1. `$XDG_CONFIG_HOME/rzbar/rzbarc`
2. `$HOME/.config/rzbar/rzbarc`
3. `$HOME/.config/rzbarc`
4. `/usr/local/share/rzbarc`

Copy `default_rzbarc` to one of those locations to get started.

The file uses `key : value` lines, with `#` starting a comment.

### Layout

| Key                  | Description                                      |
|----------------------|--------------------------------------------------|
| `bar_position`       | `top`, `bottom`, `left` or `right`               |
| `bottom_bar`         | Legacy alias: `true` = bottom, `false` = top     |
| `height`             | Bar thickness in pixels                          |
| `vertical_padding`   | Space above/below (or left/right) the bar        |
| `horizontal_padding` | Space left/right (or above/below) the bar        |
| `text_padding`       | Padding used when centring text                  |
| `border`             | `true` or `false`                                |
| `border_width`       | Border width in pixels                           |
| `background_colour`  | Background colour, e.g. `#171717`                |
| `foreground_colour`  | Default text colour                              |
| `border_colour`      | Border colour                                    |
| `font`               | Xft/fontconfig font family                       |
| `font_size`          | Font size in pixels (`0` uses the font default)  |

### Workspaces

| Key                                 | Description                                  |
|-------------------------------------|----------------------------------------------|
| `workspaces.labels`                 | Space-separated labels (overrides EWMH names) |
| `workspaces.active_background`      | Active workspace background                  |
| `workspaces.active_foreground`      | Active workspace text                        |
| `workspaces.inactive_background`    | Inactive workspace background                |
| `workspaces.inactive_foreground`    | Inactive workspace text                      |
| `workspaces.padding_left`           | Left padding inside a workspace box          |
| `workspaces.padding_right`          | Right padding inside a workspace box         |
| `workspaces.spacing`                | Space between workspace boxes                |
| `workspaces.position`               | `left`, `center`/`centre` or `right`         |

### Modules

Modules are numbered and run their command on a fixed interval:

```sh
module.0.name     : clock
module.0.cmd      : date '+%H:%M:%S'
module.0.enabled  : true
module.0.interval : 1
```

The fields are `name`, `cmd` (or `command`), `enabled` and `interval` (or
`refresh_interval`). Only the first line of output is used; additional lines
are joined with a space.

## System tray

rzbar can host a system tray (notification area) on one monitor:

| Key                | Description                                      |
|--------------------|--------------------------------------------------|
| `tray`             | Enable the system tray (`true`/`false`)           |
| `tray_position`    | `left` or `right` (default `right`)               |
| `tray_monitor`     | Monitor index hosting the tray (default `0`)      |

Tray icons are embedded with the XEMBED protocol.

## Per-monitor workspaces

`rzbar` reads `_RZWM_CURRENT_DESKTOPS` from the root window. The property is a
CARDINAL array with one workspace number per monitor in Xinerama order. If the
property is absent (for example under a window manager that has a single global
desktop), `rzbar` falls back to `_NET_CURRENT_DESKTOP` and highlights the same
workspace on every bar.

## License

GNU General Public License v3. See [LICENSE](LICENSE).
