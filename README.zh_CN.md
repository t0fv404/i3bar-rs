# i3bar-rs

[English](README.md) | [简体中文](README.zh_CN.md)

`i3bar-rs` 是一个兼容 `i3bar` 的轻量级状态栏，适用于基于 wlroots 的 Wayland 合成器。它为 [river-classic](https://codeberg.org/river/river-classic) 和 [niri](https://github.com/YaLTeR/niri) 提供原生的标签/工作区支持。

> 本项目是 `i3bar-rs` 的维护分支。项目名称使用 `i3bar-rs`。

## 支持的合成器

- [river-classic](https://codeberg.org/river/river-classic)（feature `river-classic`，默认启用）
- [niri](https://github.com/YaLTeR/niri)（feature `niri`，默认启用）
- 其他基于 wlroots 的合成器可以将本程序作为通用的 `i3bar` 兼容状态栏使用；未启用特定合成器 feature 时，仅显示状态命令的输出。

## 暂缺功能

目前暂不支持：

- `border[_top|_right|_bottom|_left]`
- 点击事件缺少部分信息（例如 `x`、`y`、`width` 等）

## 功能特性

- 为 `river-classic` 和 `niri` 提供原生标签/工作区以及布局/模式显示
- `short_text` 切换采用“渐进式”行为（参见 https://github.com/i3/i3/issues/4113）
- 支持圆角
- 支持 StatusNotifierItem 托盘图标，并可配置右键菜单命令
- 使用 `pkill -SIGUSR1 i3bar-rs` 显示/隐藏状态栏
- 支持按输出设备覆盖配置
- 支持颜色混合和触摸板滚动选项

## 依赖

- Rust 工具链（stable）
- Pango 开发文件：Debian/Ubuntu 上为 `libpango1.0-dev`，Fedora 上为 `pango-devel`，Arch Linux 上为 `pango`
- 支持 `wlr-layer-shell` 的 Wayland 合成器

## 构建与安装

克隆仓库并从源码构建：

```sh
git clone https://github.com/t0fv404/i3bar-rs.git
cd i3bar-rs
cargo build --release
```

生成的二进制文件位于 `target/release/i3bar-rs`。如需安装到 Cargo 的二进制目录：

```sh
cargo install --path . --locked
```

默认会编译 `river-classic` 和 `niri` 支持。如果只需要其中某个合成器支持，可以这样构建：

```sh
# 仅 river-classic
cargo build --release --no-default-features --features river-classic

# 仅 niri
cargo build --release --no-default-features --features niri
```

## 使用

将状态栏加入合成器的启动脚本：

- river-classic：在 river 初始化脚本中添加 `riverctl spawn i3bar-rs`
- niri：在 `config.kdl` 中添加 `spawn-at-startup "i3bar-rs"`
- 其他合成器：在启动脚本中运行 `i3bar-rs`

切换状态栏显示/隐藏：

```sh
pkill -SIGUSR1 i3bar-rs
```

使用自定义配置文件：

```sh
i3bar-rs --config /path/to/config.toml
```

## 配置

配置文件位于 `$XDG_CONFIG_HOME/i3bar-rs/config.toml` 或 `~/.config/i3bar-rs/config.toml`。也可以通过 `--config` 指定其他文件。

默认配置如下（所有参数均为可选）：

```toml
# 状态生成命令。
# 可选：不设置时，状态栏仅显示标签和布局名称。
# command = "your command here"

# 托盘右键菜单命令。
# 可选：默认为 "dmenu"。字符串按空白拆分为程序和参数（不经过 shell）。
# menu_command = "rofi -dmenu"

# 托盘图标与其右侧状态块之间的间距（像素）。
tray_gap = 8.0

# 颜色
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

# 字体和尺寸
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
blocks_margin_right = 4.0 # 最右侧状态块与状态栏右边缘的间距

# 其他
position = "top" # 可选 "top" 或 "bottom"
layer = "top" # 可选 "top"、"overlay"、"bottom" 或 "background"
hide_inactive_tags = true
invert_touchpad_scrolling = true
show_tags = true
show_layout_name = true
blend = true # 标签/块的颜色是否与状态栏背景混合
show_mode = true
start_hidden = false # 状态栏启动时是否处于隐藏状态

# 合成器特定选项
# 仅在构建时启用了对应 feature 时生效
# （见上文“构建与安装”）。
[wm.river-classic]
max_tag = 9 # 仅显示前九个标签（需要启用 "river-classic" feature）

# 按输出设备覆盖配置
# [output.your-output-name]
# 目前仅提供 "enable" 选项
# enable = false
#
# 可以添加任意数量的覆盖配置
# [output.eDP-1]
# enable = false
```

旧的 `[wm.river]` 配置表仍可作为 `[wm.river-classic]` 的别名使用。

## 渐进式短文本模式与圆角的实现方式

部分状态栏生成器会为同一个逻辑块使用多个 "json block" 来实现按钮等功能。

_短文本管理和圆角处理均以逻辑块为单位进行。_

`i3bar-rs` 将逻辑块定义为一组连续的、具有相同 `name` 的 "json block"。
此外，只有最后一个 "json block" 可以具有非零（或未设置）的 `separator_block_width`，
其他 "json block" 都应显式将其设为 0。如果你认为这一定义不是最佳方案，欢迎提交新的 GitHub issue。

## `blocks_overlap` 选项

有时 `pango` 会在 powerline 分隔符和块之间留下缝隙。此时可以将 `blocks_overlap` 设置为希望块之间重叠的像素数。通常设置为 `1` 即可。
