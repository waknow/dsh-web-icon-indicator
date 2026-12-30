# dsh-web-icon-indicator

> 📖 [English](README.md) · [中文文档](README.zh.md) · 📝 [更新记录](CHANGELOG.md) · [Releases](https://github.com/waknow/dsh-web-icon-indicator/releases) · 🎨 [在线演示](https://waknow.github.io/dsh-web-icon-indicator/)

[![awesome · DSH plugin](https://awesome-dsh-plugin.com/badge.svg)](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)
[![npm version](https://img.shields.io/npm/v/dsh-web-icon-indicator)](https://www.npmjs.com/package/dsh-web-icon-indicator)
[![npm downloads](https://img.shields.io/npm/dm/dsh-web-icon-indicator)](https://www.npmjs.com/package/dsh-web-icon-indicator)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

> **适用版本** —— Web 版：DSH ≥ 0.1.2-rc.1；Desktop 桌面版：DSH ≥ 0.4。已在 DSH 0.4.1-alpha.1（Web + Desktop）上实测。

把 DSH 会话状态——`待机` / `运行中` / `提问` / `完成`——实时显示到**浏览器标签页 favicon**和**侧栏工作区文件夹图标**上：Web 版看标签页，Desktop 桌面版看侧栏工作区图标；后台标签页、多会话、多工作区和多 Agent 都能一眼判断是否需要处理。

> 🎨 **在线演示** — <https://waknow.github.io/dsh-web-icon-indicator/> · 在浏览器里直接体验四种状态、多 Agent 计数与全部特效，无需安装。试玩间还能驱动演示页自身标签页的真实 favicon——正如插件在 DSH 页面里做的那样。

### 🎯 30 秒判断：它适合你吗？

**适合你，如果：**

- 你用 **DSH Web（浏览器）** 或 **DSH Desktop（桌面版）**，并且经常同时开多个会话或多个工作区。
- 你常把 DSH 标签页放在后台，希望不切过去就能看出会话是在运行、等你回答、刚完成还是空闲。
- 你同时使用多个 DSH 实例，想用颜色区分它们。
- 你喜欢可自定义外观（颜色、特效、周期），但不想手写 YAML。

**不太适合：**

- 你只用 **DSH TUI / 纯终端**：没有浏览器标签页或桌面侧栏图标可显示。
- 你主要用 **Safari** 看 Web 版，且最在意标签页 favicon：Safari 的动态 favicon 支持有限（详见[兼容性与已知限制](#兼容性与已知限制)）。
- 你需要**系统级通知、声音或消息推送**：本插件只在 DSH 界面内显示图标状态。

> 🖥️ **Desktop 桌面版**：桌面窗口没有浏览器标签栏，favicon 不是桌面版的可见效果；桌面版主要看**侧栏工作区文件夹图标**和**插件设置页**（DSH ≥ 0.4，需将插件安装到 `desktop` profile）。

## ✨ 功能特性

- **会话状态一眼可见** —— 待机、运行中、提问、完成四种状态直接显示在图标上；提问和审批等待会高亮为“提问中”。
- **Web 与 Desktop 双端支持** —— Web 版看浏览器标签页图标；Web 和 Desktop 的侧栏工作区文件夹也会同步状态（Desktop 没有标签栏，主要看侧栏图标和设置页）。
- **多 Agent、多工作区一目了然** —— 超过一个活跃会话时直接显示数量（上限 `99+`）；每个工作区独立汇总自己的状态和活跃会话数，空闲时恢复原生文件夹。
- **好看且好区分** —— 6 种特效、每个状态可自定义颜色和周期；多个 DSH 实例可用不同默认色区分；深色主题自动适配。
- **可视化配置，改完即生效** —— 在插件页里直接编辑，保存后约 1 秒同步，无需刷新或重启。
- **后台与断线也稳定** —— 后台标签页仍会更新；Host 重启或后端断开后自动恢复，不会丢失图标。

## 🎬 效果预览

四个默认状态在浏览器标签页中的实际效果（`提问` 那条鲸鱼真的在闪烁）：

<p align="center">
  <img src="assets/states-default.svg" width="420" alt="默认状态：待机深色鲸鱼、运行中黄色、提问红/黄闪烁、完成绿色">
</p>

| 状态 | 默认颜色 | 默认效果 |
| --- | --- | --- |
| 待机 | 深色鲸鱼（深色主题自动变白，可用默认图标颜色覆盖） | 静止 |
| 运行中 | 黄色 | 静止 |
| 提问 | 红/黄 | 闪烁 |
| 完成 | 绿色 | 静止，保持片刻后回到待机 |

### 多个 Agent 同时运行时

同时有超过一个活跃会话时，图标会变成实时数量块（上限 `99+`），颜色和动效跟随当前状态；数量回到 0–1 时恢复鲸鱼。

<p align="center">
  <img src="assets/multi-agent-count.svg" width="576" alt="活跃会话 0 个显示待机鲸鱼、1 个显示对应状态鲸鱼、2 个及以上显示数字块">
</p>

## ✨ 可选特效

下面每个预览都是插件实际渲染的鲸鱼效果：

| 特效 | 说明 | 预览 |
| --- | --- | --- |
| `static` | 静止单色 | <img src="assets/effects/static.svg" width="56" alt="静止特效预览"> |
| `blink` | 两种颜色交替闪烁 | <img src="assets/effects/blink.svg" width="56" alt="闪烁特效预览"> |
| `breath` | 平滑呼吸渐变 | <img src="assets/effects/breath.svg" width="56" alt="呼吸特效预览"> |
| `rainbow` | 彩虹色循环 | <img src="assets/effects/rainbow.svg" width="56" alt="彩虹特效预览"> |
| `heartbeat` | 心跳脉冲 | <img src="assets/effects/heartbeat.svg" width="56" alt="心跳特效预览"> |
| `bounce` | 上下跳动 | <img src="assets/effects/bounce.svg" width="56" alt="跳动特效预览"> |

想边改颜色边看效果？打开[动态配色演示](demo/dynamic-color.html)，选择状态和特效即可实时预览。

## 安装

需要 **Web 版 DSH ≥ 0.1.2-rc.1**，**Desktop 桌面版 DSH ≥ 0.4**。推荐使用 DSH 自带的插件管理器安装。

### 方式一：DSH 内置插件管理器（推荐）

**Web 版**

1. 打开 DSH Web GUI，进入左侧 **插件** 页面。
2. 点击右上角 **添加插件**，输入 `dsh-web-icon-indicator`（或本仓库的 Git 地址 / 本地路径）。
3. 按提示完成安装并启用，然后**刷新页面**。

**Desktop 桌面版**

1. 打开桌面版，进入左侧 **插件** 页面。
2. 点击右上角 **添加插件**，输入 `dsh-web-icon-indicator`（开发时填本仓库路径）。
3. 安装完成后**完整退出并重新打开桌面应用**（仅刷新页面不够）。

> 桌面版没有浏览器标签栏，主要可见效果是**侧栏工作区文件夹图标**和**插件设置页**。
>
> 较旧的 DSH 版本可能没有内置插件管理器；Web 版可直接使用下方命令行安装。

### 方式二：命令行安装（Web 版）

`desktop` profile 由桌面应用独占管理，请使用上面的内置插件管理器安装。Web 版可在终端运行：

从 npm 安装：

```bash
dsh plugin --profile web add dsh-web-icon-indicator@latest
```

从 Git 源码安装：

```bash
dsh plugin --profile web add github:waknow/dsh-web-icon-indicator
```

或从本地目录 / tarball 安装：

```bash
dsh plugin --profile web add <路径或tarball>
```

## 配置

打开 DSH 左侧的 **插件** 页面，选择 **dsh-web-icon-indicator**，即可在插件页的设置表单中调整：

- **默认图标颜色**：待机图标的颜色；多个 DSH 实例可以用不同颜色区分。
- **提问驻留 / 完成驻留**：对应状态至少显示多久。
- **状态外观**：`运行中`、`提问`、`完成` 各自的特效、颜色和周期。

修改保存后约 1 秒生效，无需刷新或重启。需要 YAML 配置或查看全部选项，见[技术参考](docs/technical.zh.md#配置)。

## 兼容性与已知限制

- **浏览器**：Chrome、Edge、Firefox 的标签页实时图标效果最好；Safari 的动态 favicon 支持不稳定，可能只显示静态图标或需要刷新。
- **Desktop 桌面版**：没有浏览器标签栏，不显示标签页图标；主要效果是侧栏工作区图标和设置页。安装或更新后请完整重启桌面应用一次。
- **侧栏工作区图标**：属于对 DSH 侧栏的增强显示；如果 DSH 未来调整侧栏结构，会自动退回原生文件夹，不影响其他功能。
- **TUI / 纯终端**：没有浏览器页面或桌面侧栏，因此不显示图标。

## 更多文档

- [技术参考](docs/technical.zh.md)：完整配置项、实现原理、插件页图标与兼容性细节
- [Safari favicon 研究](docs/safari-favicon-research.md)
- [更新记录](CHANGELOG.md)

## 许可

MIT
