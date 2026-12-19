# i3bar-rs

[English](README.md) | [简体中文](README.zh_CN.md)

`i3bar-rs` is a lightweight `i3bar`-compatible status bar for wlroots-based Wayland compositors. It provides native tag/workspace support for [river-classic](https://codeberg.org/river/river-classic) and [niri](https://github.com/YaLTeR/niri).

## Supported compositors

- [river-classic](https://codeberg.org/river/river-classic) (feature `river-classic`, enabled by default)
- [niri](https://github.com/YaLTeR/niri) (feature `niri`, enabled by default)
- Other wlroots-based compositors can use the bar as a generic `i3bar`-compatible status bar; without a compositor-specific feature, only status command output is displayed.

## Missing

Things that are missing (for now):

- `border[_top|_right|_bottom|_left]`
- Click events lack some info (such as `x`, `y`, `width`, etc.)

## Features

- Native tags/workspaces and layout/mode display for `river-classic` and `niri`
- `short_text` switching is "progressive" (see https://github.com/i3/i3/issues/4113)
- Support for rounded corners
- StatusNotifierItem tray icons with a configurable context menu command
- Show/hide the bar with `pkill -SIGUSR1 i3bar-rs`
- Per-output configuration overrides
- Color blending and touchpad scrolling options

## Requirements

- Rust toolchain (stable)
- Pango development files: `libpango1.0-dev` on Debian/Ubuntu, `pango-devel` on Fedora, `pango` on Arch Linux
- A Wayland compositor supporting `wlr-layer-shell`

## Build and install

Clone the repository and build from source:

```sh
git clone https://github.com/t0fv404/i3bar-rs.git
cd i3bar-rs
cargo build --release
```

The binary is produced at `target/release/i3bar-rs`. To install it into Cargo's binary directory:

```sh
cargo install --path . --locked
```

By default, support for `river-classic` and `niri` is compiled in. To build with only the compositor(s) you need:

```sh
# river-classic only
cargo build --release --no-default-features --features river-classic

# niri only
cargo build --release --no-default-features --features niri
```

## Usage

Add the bar to your compositor startup:

- river-classic: add `riverctl spawn i3bar-rs` to your river init script
- niri: add `spawn-at-startup "i3bar-rs"` to your `config.kdl`
- Other compositors: run `i3bar-rs` from your compositor's startup script

Toggle the bar visibility:

```sh
pkill -SIGUSR1 i3bar-rs
```

Use a custom configuration file:

```sh
i3bar-rs --config /path/to/config.toml
```

## Configuration

The configuration file is read from `$XDG_CONFIG_HOME/i3bar-rs/config.toml` or `~/.config/i3bar-rs/config.toml`. A different file can be specified with `--config`.

The default configuration (every parameter is optional):

```toml
# The status generator command.
# Optional: with no status generator the bar will display only tags and layout name.
# command = "your command here"

# Tray context menu command.
# Optional: defaults to "dmenu". The string is split on whitespace into
# program and arguments (no shell is involved).
# menu_command = "rofi -dmenu"

# Gap in pixels between the tray icons and the status blocks to their right.
tray_gap = 8.0

# Colors
background = "#282828ff"
color = "#ffffffff"
separator = "#9a8a62ff"
tag_fg = "#d79921ff"
tag_bg = "#282828ff"
tag_focused_fg = "#1d2021ff"
tag_focused_bg = "#689d68ff"
tag_urgent_fg = "#282828ff"
tag_urgent_bg = "#cc241dff"
tag_inactive_fg = "#d79921ff"
tag_inactive_bg = "#282828ff"

# The font and various sizes
font = "monospace 10"
height = 24
margin_top = 0
margin_bottom = 0
margin_left = 0
margin_right = 0
separator_width = 2.0
tags_r = 0.0
tags_padding = 25.0
tags_margin = 0.0
blocks_r = 0.0
blocks_overlap = 0.0
blocks_margin_right = 4.0 # gap between the rightmost block and the bar edge

# Misc
position = "top" # either "top" or "bottom"
layer = "top" # one of "top", "overlay", "bottom" or "background"
hide_inactive_tags = true
invert_touchpad_scrolling = true
show_tags = true
show_layout_name = true
blend = true # whether tags/blocks colors should blend with bar's background
show_mode = true
start_hidden = false # whether the bar is initially in the 'hidden' state

# WM-specific options
# Only effective when the corresponding WM feature is enabled at build time
# (see "Build and install" above).
[wm.river-classic]
max_tag = 9 # Show only the first nine tags (requires the "river-classic" feature)

# Per output overrides
# [output.your-output-name]
# right now only "enable" option is available
# enable = false
#
# You can have any number of overrides
# [output.eDP-1]
# enable = false
```

The old `[wm.river]` table is accepted as an alias for `[wm.river-classic]`.

## How progressive short mode and rounded corners work

Some status bar generators use more than one "json block" per logical block to implement, for example, buttons.

_Short text management and corner rounding are performed on a per-logical-block basis._

`i3bar-rs` defines a logical block as a continuous series of "json blocks" with the same `name`.
Also, only the last "json block" is allowed to have a non-zero (or absent) `separator_block_width`;
all the other "json blocks" should explicitly set it to zero. If you think this definition is not
the best one, feel free to open a new GitHub issue.

## `blocks_overlap` option

Sometimes `pango` leaves a gap between powerline separators and the blocks. In this case, you can set the `blocks_overlap` option to the number of pixels you want your blocks to overlap. Usually, `1` is a good choice.
