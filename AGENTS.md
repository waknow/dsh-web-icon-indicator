# AGENTS.md

Agent instructions for `dsh-web-icon-indicator` — a DSH bundle plugin showing session state on the browser tab favicon and sidebar workspace folder icons (Web + Desktop).

## Before you start

- **No build step or linter.** Do not invent or run one. Automated check: `npm test` (= `node test/verify.js`). Zero-build by design: do not add build/test tooling, linters or dependencies without an explicit request.
- **Manual loop**: `dsh plugin --profile web add <this-repo-path>` then `curl http://localhost:3080/dsh-web-icon-status.json`. The `desktop` profile is Electron-managed: install/update via the built-in plugin manager and fully restart the Desktop app (page reload is not enough).
- **Read on demand** (don't load details you don't need):

  | Need | Read |
  | --- | --- |
  | Settings page contract, UI/card rules, workflows, release, testing, full constraints | [docs/development.md](docs/development.md) |
  | Config/settings internals, Plugins-page artwork, browser compatibility | [docs/technical.md](docs/technical.md) / [docs/technical.zh.md](docs/technical.zh.md) |
  | Product-facing docs | [README.md](README.md) / [README.zh.md](README.zh.md) |

- **Upstream DSH**: <https://github.com/deepseek-ai/deepseek-harness>. Installed packages are built/minified and may lag or lead `main`; readable sources are in the repo. Match the installed version tag first when behavior differs.

## Project map

| Path | Role |
| --- | --- |
| `lib/index.js` | Host: Cordis plugin, state machine, routes, injected script, `Config` schema — the file to edit for host behavior |
| `lib/client.js` | Browser half: hand-written ModuleLoader bundle for the settings card (no bundler) |
| `lib/types/` | Public config/aggregate and client types — keep in sync with both halves |
| `icons/base.svg` | Single whale template (`__COLOR__` placeholder); filename is route-locked — immutable |
| `icons/plugin.svg` | Static Plugins-page artwork (`package.json.icon`), identical to `docs/assets/favicon.svg` |
| `cordis.patch.yml` | Profile install patch (`dsh.bundle.patch`) |
| `docs/` | Showcase site + `technical*.md` (reference) + `development.md` (dev guide) + Safari research |
| `README*.md` | Product docs (EN/zh); keep both in sync, keep technical detail in `docs/` |

## Must not break

- **Contract & settings**: default export `{ name, inject, Config, apply, SETTINGS_NAMESPACE, LEGACY_SETTINGS_NAMESPACE, CONFIG_SCHEMA }`; `inject` = `webServer, agents, fs`. Never inject `timer`/`std:timer` (resolve weakly via `ctx.get`); legacy settings registration is feature-detected. `lib/client.js` hard-injects only `slots, locale`; settings providers are weak reads. Keep the modern bundle slot + legacy line working; namespaces `dsh-web-icon-indicator` and `web-icon-indicator`; never value-import UI chrome across plugins.
- **Script delivery**: use structured `webserver/index-inject` rows when `webServer.collectIndexInjections` exists (DSH ≥ 0.4; required by Desktop), `tapIndex` only as legacy fallback; register exactly one carrier. Keep the `window.__DSH_WEB_ICON_INDICATOR__` guard and no literal `</script` in row text.
- **State**: state lives in module Maps/Sets keyed by agent id; priority `asking > running > done > idle`; only `scheduleAskCheck` may unpin `asking`; keep `reconcile()` on every status request; `workspaceRegistry` stays a weak `ctx.get` read (omit `workspaces` if absent).
- **Routes/config**: `statusPath` / `iconPathPrefix` are composition-only and non-`.volatile()` (baked at registration); `Config` defaults mirror `DEFAULTS`; host-plane only (never an agent preset).
- **Browser script**: all effects are JS (no SVG CSS animation); keep first-frame + hidden-tab/poll fallbacks; normalize the theme-scoped favicon pair to one `rel=icon` link and capture the original after; keep the poll alive across failures with offline-safe restore (never write the server URL back); sync `states` in `.then()` only; workspace decoration must fall back to the native folder.
- **Style**: small, localized changes to `lib/index.js` / `lib/client.js`; commits `init:` / `feat:` / `fix:` / `docs:`.

## After a change

- Run `npm test`; for behavior/config/icon changes update both READMEs and the relevant docs.
- Manual checklist: [docs/development.md#testing](docs/development.md#testing).
