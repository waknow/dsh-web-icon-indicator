# dsh-web-icon-indicator

> 📖 [中文文档](README.zh.md) · [English](README.md) · 📝 [Changelog](CHANGELOG.md) · [Releases](https://github.com/waknow/dsh-web-icon-indicator/releases) · 🎨 [Live demo](https://waknow.github.io/dsh-web-icon-indicator/)

[![awesome · DSH plugin](https://awesome-dsh-plugin.com/badge.svg)](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)
[![npm version](https://img.shields.io/npm/v/dsh-web-icon-indicator)](https://www.npmjs.com/package/dsh-web-icon-indicator)
[![npm downloads](https://img.shields.io/npm/dm/dsh-web-icon-indicator)](https://www.npmjs.com/package/dsh-web-icon-indicator)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

> **Compatibility** — Web app: DSH ≥ 0.1.2-rc.1; DSH Desktop: DSH ≥ 0.4. Tested on DSH 0.4.1-alpha.1 (Web + Desktop).

DSH session state — `idle` / `running` / `asking` / `done` — mirrored live on both the **browser tab favicon** and the **sidebar workspace folder icon**: Web shows it in the tab, Desktop shows it on the workspace folders. Background tabs, multiple sessions, multiple workspaces and multiple agents are readable at a glance.

> 🎨 **Live demo** — <https://waknow.github.io/dsh-web-icon-indicator/> · see the four states, the multi-agent counter and every effect rendered live in your browser, no install needed. The playground even drives the demo page's own tab favicon, exactly like the plugin does on a DSH page.

### 🎯 30-second fit check

**Great fit if you:**

- use **DSH Web (browser)** or **DSH Desktop** and often keep several sessions or workspaces open at once;
- leave DSH tabs in the background and want to know whether a session is running, waiting for you, just finished, or idle without switching tabs;
- run multiple DSH instances and want a colour to tell them apart;
- like a configurable look (colours, effects, timing) without hand-writing YAML.

**Not for you if:**

- you only use **DSH TUI / terminal**: there is no browser tab or desktop sidebar icon to paint;
- you mainly use **Safari** with the Web app and care most about the tab favicon: Safari's dynamic favicon support is limited (see [Compatibility and limitations](#compatibility-and-limitations));
- you need **system notifications, sound, or push messages**: this plugin only draws state icons inside the DSH UI.

> 🖥️ **DSH Desktop**: the desktop window has no browser tab strip, so the favicon is not visible there; the desktop effects are the **sidebar workspace folder icons** and the **plugin settings page** (**DSH ≥ 0.4**, installed into the `desktop` profile).

## ✨ What it does

- **Session state at a glance** — idle, running, asking and done states appear right on the icon; prompts and approval waits highlight as asking.
- **Web and Desktop support** — the Web app shows status on the browser tab favicon; both Web and Desktop also mirror it on sidebar workspace folder icons (Desktop has no tab strip, so the workspace icons and settings page are its main effects).
- **Multiple agents and workspaces at a glance** — more than one active session shows a live count (up to `99+`); each workspace aggregates its own state and active count, and returns to the native folder when idle.
- **Good-looking and easy to tell apart** — 6 effects, per-state colors and cycle; different DSH instances can use different default colors; dark theme adapts automatically.
- **Visual settings, live updates** — edit in the plugin page; changes apply in ~1 s without reload or restart.
- **Background and outage resilient** — background tabs keep updating; host restarts or backend outages recover automatically without losing the icon.

## 🎬 Visual preview

The four default states, exactly as they appear in the browser tab (the `asking` whale really blinks):

<p align="center">
  <img src="assets/states-default.svg" width="420" alt="Default states: idle dark whale, running yellow, asking red/yellow blinking, done green">
</p>

| State | Default color | Default effect |
| --- | --- | --- |
| Idle | Dark whale (turns white in dark theme; can be overridden with the default icon color) | Static |
| Running | Yellow | Static |
| Asking | Red / yellow | Blink |
| Done | Green | Static, then back to idle after a short hold |

### Multiple agents at once

When more than one session is active, the icon becomes a live count block (capped at `99+`), with the color and motion of the current state. It returns to the whale when 0–1 sessions are active.

<p align="center">
  <img src="assets/multi-agent-count.svg" width="576" alt="0 active sessions show the idle whale, 1 shows the state whale, 2 or more show the count block">
</p>

## ✨ Effects

Every preview below is the actual whale rendering used by the plugin:

| Effect | What it looks like | Preview |
| --- | --- | --- |
| `static` | Still single color | <img src="assets/effects/static.svg" width="56" alt="static effect preview"> |
| `blink` | Alternates between two colors | <img src="assets/effects/blink.svg" width="56" alt="blink effect preview"> |
| `breath` | Smooth breathing fade | <img src="assets/effects/breath.svg" width="56" alt="breath effect preview"> |
| `rainbow` | Cycles through rainbow hues | <img src="assets/effects/rainbow.svg" width="56" alt="rainbow effect preview"> |
| `heartbeat` | Heartbeat pulse | <img src="assets/effects/heartbeat.svg" width="56" alt="heartbeat effect preview"> |
| `bounce` | Hops up and down | <img src="assets/effects/bounce.svg" width="56" alt="bounce effect preview"> |

Want to tweak colors and watch the icon change live? Open the [dynamic color demo](demo/dynamic-color.html) and pick a state and effect.

## Install

Requires **DSH ≥ 0.1.2-rc.1** for the Web app and **DSH ≥ 0.4** for DSH Desktop. Using DSH's built-in plugin manager is recommended.

### Option 1: DSH built-in plugin manager (recommended)

**Web**

1. Open the DSH Web GUI and go to **Plugins** in the sidebar.
2. Click **Add plugin** at the top right and enter `dsh-web-icon-indicator` (or this repo's Git URL / local path).
3. Complete the install, enable it, then **refresh the page**.

**Desktop**

1. Open DSH Desktop and go to **Plugins** in the sidebar.
2. Click **Add plugin** at the top right and enter `dsh-web-icon-indicator` (or this repo's local path for development).
3. **Fully quit and reopen the Desktop app** after installing (a page reload alone is not enough).

> DSH Desktop has no browser tab strip; its main visible effects are the **sidebar workspace folder icons** and the **plugin settings page**.
>
> Older DSH releases may not include the built-in plugin manager; on the Web app you can use the command line below instead.

### Option 2: Command line (Web)

The `desktop` profile is managed exclusively by the Electron app — use the built-in plugin manager above for Desktop. For the Web app, run in a terminal:

Install from npm:

```bash
dsh plugin --profile web add dsh-web-icon-indicator@latest
```

From the Git source:

```bash
dsh plugin --profile web add github:waknow/dsh-web-icon-indicator
```

Or from a local directory / tarball:

```bash
dsh plugin --profile web add <path-or-tarball>
```

## Configure

Open **Plugins** in the DSH sidebar, select **dsh-web-icon-indicator**, and edit the settings form on the plugin page:

- **Default icon color**: the idle icon color; use different colors to tell multiple DSH instances apart.
- **Asking hold / Done hold**: how long each state stays visible at minimum.
- **State appearance**: the effect, colors and cycle for `running`, `asking` and `done`.

Changes apply about 1 second after saving, with no reload or restart. For YAML configuration and the full option reference, see the [technical reference](docs/technical.md#configure).

## Compatibility and limitations

- **Browsers**: Chrome, Edge and Firefox give the best live tab-icon results; Safari's dynamic favicon support is unreliable and may show a static icon or need a refresh.
- **DSH Desktop**: no browser tab strip, so no tab icon; the main effects are the sidebar workspace icons and settings page. Fully restart the Desktop app after installing or updating.
- **Sidebar workspace icons**: an enhancement on top of the DSH sidebar; if the sidebar structure changes in a future DSH version, they fall back to the native folder without affecting other features.
- **TUI / terminal only**: no browser page or desktop sidebar, so no icon is shown.

## More documentation

- [Technical reference](docs/technical.md): full configuration, implementation, Plugins-page artwork and compatibility details
- [Safari favicon research](docs/safari-favicon-research.md)
- [Changelog](CHANGELOG.md)

## License

MIT
