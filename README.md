# Win11 Menu for Cinnamon · 双栏 + 拼音索引改造版

Windows 11 风格的 Cinnamon 开始菜单，并在上游项目
[Grekto-dev/win11-like-cinnamon-menu](https://github.com/Grekto-dev/win11-like-cinnamon-menu)
的基础上做了「双栏布局 + 中文拼音分组 + 字母索引跳转」的改造，日常在 Linux Mint 22.3（Cinnamon 6.6）上使用。

> Windows 11 style Start menu applet for Cinnamon, with a two-pane layout,
> pinyin-based A–Z grouping for Chinese application names, and a working
> alphabet index. UI strings are Chinese in these screenshots.

## 截图

开始菜单（左栏：按字母分组的全部应用；右栏：固定应用 + 最近使用）

![开始菜单](shots/01-start-menu.png)

拼音首字母索引（点任意分组字母展开，点字母精确滚动到该分组）

![拼音索引](shots/02-pinyin-index.png)

## 功能

- **双栏结构**：左栏全部应用（固定表头 + 独立滚动），右栏固定应用与最近使用（独立滚动），行为接近 Win11。
- **中文按拼音首字母分组**：内嵌 GB2312 一级字库 3755 字的拼音首字母表，中文应用名会归入 A–Z，而不是全部堆进 `#`。
- **菜单居左弹出**：紧贴开始按钮，不再屏幕居中。
- **拼音索引**：点击任意分组字母打开 A–Z（含 `#`）索引；不可用的字母置灰；点击字母精确滚动到对应分组标题。
- **过渡动画**：
  - 菜单打开动画在内容构建完成之后才开始播放（主线程空闲，帧率稳定），淡入 + 轻微下滑，`EASE_OUT_CUBIC` 200ms；
  - 拼音索引进场逐行淡入、错峰 18ms；
  - 从索引返回列表时列表淡入。
- **按需构建**：全部应用的行只在接近视口时创建，打开菜单不会一次性实例化上千个 actor。

## 安装

```bash
git clone https://github.com/SilverCirno/win11-menu-cinnamon.git \
  ~/.local/share/cinnamon/applets/win11-menu@cinnamon
```

然后在「系统设置 → 小程序」里添加 *Win11-Like Cinnamon Menu*，或替换面板左端的菜单小程序：

```bash
gsettings set org.cinnamon enabled-applets \
  "$(gsettings get org.cinnamon enabled-applets | sed "s/menu@cinnamon.org:0/win11-menu@cinnamon:0/")"
```

重载 Cinnamon 使改动生效（`Ctrl+Alt+Esc` 或注销重新登录）。

建议的尺寸设置（系统设置 → 小程序 → Win11-Like Cinnamon Menu）：

| 设置 | 值 |
| --- | --- |
| `menu-size` | `custom` |
| `custom-menu-width` | `891` |
| `custom-menu-height` | `830` |
| `center-menu-on-screen` | `false` |

左栏宽度由 `applet.js` 里的 `LEFT_PANE_RATIO`（默认 `0.3816`）控制，与上面的菜单宽度配套。

## 相对上游的改动

完整补丁见 [`changes-applet.diff`](changes-applet.diff) 与 [`changes-stylesheet.diff`](changes-stylesheet.diff)，主要包括：

1. `_buildStartModeView` 拆成两栏：`startPaneRow` + 左栏（`leftPaneBox`，表头固定、列表滚动）+ 右栏（`rightPaneScrollView`）。
2. `_applyTwoPaneMetrics()` / `_getAllAppsPaneMetrics()`：按真实 section 内边距计算两栏宽度，两栏都显式 `set_width` + `expand: false`，切换视图时右栏不会位移。
3. 内嵌 `PINYIN_LETTERS` 拼音首字母表和 `groupLetterForName()`，分组时把中文名映射到 A–Z。
4. 固定区不再被"空列表即重新播种"的逻辑覆盖：加 `~/.cache/win11-menu/pinned-seeded` 标记，只播种一次；为空时整块 Pinned 隐藏。
5. 固定图块内图标与名称居中对齐（网格按真实 padding 计算，不再居中漂移）。
6. **修复字母索引跳转**：`St.Adjustment` 只有 `value / upper / page_size` 属性，没有 `get_value()/set_value()/get_upper()`，旧代码的异常被 `try/catch` 吞掉，导致跳转随机失效。现在改用属性接口，并在跳转前把目标之前的分组真实构建出来（否则那些分组只有估算高度），下一帧再校正一次位置。
7. **打开动画帧率**：Cinnamon 原生 `PopupMenu.open()` 先启动淡入、再触发 `open-state-changed`，而插件在这个回调里构建内容，动画前几帧被阻塞。改为先 `super.open(false)` 完成构建再播放过渡；全部应用的按需构建推迟到动画结束后 220ms。

## 已知限制

- 只覆盖 GB2312 一级字库，二级字库的生僻字仍归入 `#`。
- 固定区为空时整块 Pinned 区域隐藏（有意如此）。
- 若上次是在搜索视图里关闭菜单，下次打开会回到搜索首页（上游行为）。

## 许可

GPL-3.0，与上游 [Grekto-dev/win11-like-cinnamon-menu](https://github.com/Grekto-dev/win11-like-cinnamon-menu) 一致，见 [LICENSE](LICENSE)。
