# 技术参考

本文面向开发者与需要深入了解实现细节的读者，记录配置 schema、设置页契约、插件页图标、实现原理、工作区图标与浏览器兼容性细节。日常使用请看 [README.zh.md](../README.zh.md)。

---

## 配置

所有键均可选，默认值如下。`statusPath` 与 `iconPathPrefix` 是**注册期**键：
只能在合成条目（composition entry）里设置——它们在插件挂载时就被烘进路由表与注入
脚本，因此刻意**不**进入配置页的实时表单（它们是 `Config` 字段，但非 `.volatile()`）。

| 键 | 默认值 | 含义 |
| --- | --- | --- |
| `iconsDir` | `<package>/icons/` | 单个 `base.svg` 所在目录 |
| `statusPath` | `/dsh-web-icon-status.json` | JSON 状态端点 —— **注册期（仅合成条目）** |
| `iconPathPrefix` | `/dsh-web-icon-indicator` | `base.svg` 的 URL 前缀 —— **注册期（仅合成条目）** |
| `askingHoldMs` | `3500` | 提问状态的最小保持时长 |
| `doneHoldMs` | `5000` | 完成状态保持时长，随后回到 idle |
| `defaultColor` | *（未设置）* | 默认图标颜色（待机鲸鱼的主色）—— 用于区分多个 DSH 实例；两种配色方案下都原样绘制，只有未设置的默认值才跟随配色方案；与其它状态颜色过于接近时会告警 |
| `states` | 见下 | 每个状态的视觉配置 |

> 插件页的图标**不是**配置键——它来自 `package.json.icon`
> （见[插件页图标](#插件页图标)）。`iconsDir` 只告诉 *favicon* 路由去哪里取
> `base.svg`。

`states` 中每个状态是一个对象：`{ effect, colors[], speed? }`：

```yaml
config:
  states:
    idle:    { effect: static,    colors: ['#1a1a1a'] }
    running: { effect: static,    colors: ['#FACC15'] }
    asking:  { effect: blink,     colors: ['#E5484D', '#FACC15'], speed: 400 }
    done:    { effect: static,    colors: ['#22A06B'] }
```

- **`effect`** — 取 `static | blink | breath | rainbow | heartbeat | bounce` 之一。
- **`colors`** — **数组**，多个 hex 颜色（`#rgb` / `#rrggbb`；非法项会被逐项忽略，全部无效时才回退到该状态的内置颜色）。`colors[0]` 为主色。多色特效读取更多项：`blink` 用 `colors[0]`⇄`colors[1]`，`breath` 在 `colors[0]`⇄`colors[1]` 间过渡（缺省时自动推导更深的第二色），`rainbow` 仅用 `colors[0]` 作起始色相。
- **`speed`** — 可选，该状态的周期（ms），也是 `blink` 的切换间隔。默认 `1200`。

`idle` 比较特殊：它的颜色就是 `defaultColor` 键，设置卡片**不为它提供状态条目**
（一种颜色、不做动画、也没有周期）。若 `states.idle` 来自合成条目或手写的
设置文档的用户层，仍然会被沿用——这属于向后兼容，只是无法在配置页里编辑。

每个状态条目会在默认值之上做浅合并，因此只需覆盖少量状态。示例：

```yaml
- id: dsh-web-icon-indicator
  name: 'dsh-web-icon-indicator'
  config:
    states:
      running: { effect: breath,    colors: ['#FF9900', '#FFD9A0'], speed: 900 }
      asking:  { effect: rainbow,   colors: ['#FF0000'] }
      done:    { effect: heartbeat, colors: ['#2ECC71'] }
```

### 区分多个实例（`defaultColor`）

同时开多个 DSH 实例（不同项目 / profile / 端口）时，给每个实例设一个自己的默认图标
颜色，浏览器标签页就能一眼区分，不必去改整套状态配色：

```yaml
- id: dsh-web-icon-indicator
  name: 'dsh-web-icon-indicator'
  config:
    defaultColor: '#5B8DEF'
```

- `defaultColor` 就是**待机鲸鱼的主色**。它会被折叠进 `states.idle.colors[0]`，
  因此 idle 仍保留自己配置的特效与第二色，其它状态的颜色语义（黄=运行、红/黄=提问、
  绿=完成）不受影响；不设置（默认）即等于「沿用 idle 自己的颜色」，行为与之前完全一致。
- 这是**按 DSH 实例**生效的设置，不是按标签页：同一实例的所有标签页共用它；另一个实例
  （自己的 profile，例如 `dsh web --port 3081`）可以用另一种颜色。
- **恢复默认**会把你的覆盖清回合成条目。当颜色本来就来自合成条目（`base` 层，
  用户层的 `unset` 触及不到）时，卡片改为写入 idle 自己的颜色——这样「恢复默认」真的
  能让图标回到朴素的鲸鱼色，而合成条目里配置的值仍可通过「清除覆盖」一键取回。
- **相似度告警**：当默认颜色与其它状态颜色在感知上过于接近时，你会收到告警 —— 设置卡片里
  实时显示（保存前即可见）、host 日志里记录、状态端点 `warnings` 中返回 —— 但该颜色
  仍然会被应用（告警绝不阻断保存）。度量方式是 **CIELAB 中的 CIE76 ΔE**：`ΔE < 25`
  告警，`ΔE < 12` 视为几乎相同（ΔE 2.3 是人眼恰可分辨的阈值）。比较覆盖每个状态实际
  会画出的所有填充：`asking` 闪烁的两种颜色、`breath` 的插值中间色；而 `rainbow`
  会扫过所有色相，因此任何有色默认色都会被标记。出厂默认中 `running` 与 `asking` 刻意
  共用 `#FACC15`，所以**状态之间互不比较**，只把默认色与它们逐一比较。格式非法的值会被
  忽略并上报，而不会被画到图标上。

### 设置页（DSH ≥ 0.1.2-rc.1，兼容两代 settings 契约）

插件把上面整套配置作为 Cordis `Config` schema 导出（`lib/index.js` 中的
schemastery schema），**并在宿主仍提供旧版服务时**用同一份 schema 走
`settings.installSection` 注册——两条路径在挂载时按能力探测，因此同一份 bundle
两代宿主都能用。命名空间随代际不同：**≥ 0.1.7** 按 **profile entry id** 组织实时
表单，即 `dsh-web-icon-indicator`（bundle patch 声明的行 id）；**≤ 0.1.6-alpha.1**
使用插件自定的 `web-icon-indicator`，与 0.5.x 保持一致，老用户的 section 继续生效：

- **Web GUI：** 打开 **设置 → 插件**，点开 **dsh-web-icon-indicator** 卡片，
  设置表单就直接出现在插件页上（与官方插件的位置一致）；**0.1.6-alpha.2** 虽然还在用
  旧的 `settingsScope`，但它同样渲染 bundle 插槽，因此表单位置一致。可编辑：提问/完成驻留、
  **默认图标颜色**（带配色一览与相似度告警），以及
  `running` / `asking` / `done` 三个状态各自的特效 / 颜色 / 周期。这三个状态
  各占一行可折叠条目，行首是一个**色块**——多色状态（asking）会左右分格同时显示
  红黄两色，旁边是一行「特效 · 周期」摘要（如 `Blink · 400ms`）。点击色块即打开
  系统取色弹窗（十六进制值在那里显示/输入），卡片本身不打印颜色代码——唯一例外是相似度
  告警，它会给出具体的 hex 以便定位（例如「与「运行中」的颜色 #FACC15 几乎相同（ΔE 0）」）。
  展开该行后只列出当前
  特效**实际会用到**的颜色：`blink` / `breath` 在还有空位时才多出一个 `+` 色块
  （它默认停在浏览器本来就会推导的那个更深的第二色上，且不会重复添加已有颜色），第一个
  之后的色块都可以删除；单色特效则只显示、也只保存一个色块，不会留下看不见的第二色。
  `rainbow` 不携带颜色列表：字段与色块都显示彩虹色环，色环旁另有一个**可选的起始色相**
  色块（也就是存下的 `colors[0]`）。`idle` 刻意**不占
  一行**——它只画一种颜色、不做动画，默认图标颜色就是它的全部配置。所有修改都通过
  settings 传输层暂存并保存。
- **持久化：** ≥ 0.1.7 写入 profile patch
  （`~/.dsh/profiles/<profile>/cordis.patch.yml`）中 `dsh-web-icon-indicator`
  行的 `config:` 段；≤ 0.1.6-alpha.1 写入 `~/.dsh/settings.yaml` 的
  `web-icon-indicator:` 段。两者都保持合成条目为 `base` 层；解析顺序为
  schema 默认值 → 合成条目 → 用户层。
- **无需重启服务器、无需刷新标签页**即可让配置页的修改生效：≥ 0.1.7 时实时写入
  直接提交到运行中插件的配置引用（`loader/volatile-update`——loader 不会重启插件）；
  旧一代则由 settings 服务回调注册的 `onChange`。两种情况 `askingHoldMs` /
  `doneHoldMs` 都在主机侧即时生效；各状态的视觉配置（特效 / 颜色 / 周期）会随状态
  轮询同步进正在运行的标签页，约 1 秒内生效。只有改 `lib/index.js` 里的代码级默认值
  才需要重载标签页（或重新构建 DSH Web）。
- **路由路径不是实时设置项。** `statusPath` / `iconPathPrefix` 由 `Config` 校验，但
  刻意**不加** `.volatile()`，因此不出现在实时表单里：它们已被烘进路由表与注入脚本，
  在那里生效只会让浏览器去请求服务器根本没有提供的路径。它们只存在于合成条目
  （见上方表格），改动会重新挂载插件。
- 因此实时设置面覆盖 `askingHoldMs`、`doneHoldMs`、`iconsDir`、`defaultColor`
  与 `states`。`iconsDir` 没有 schema 默认值，用户未设置时不会出现在解析后的表单中。
- 浏览器半区是手写的 `lib/client.js`（ModuleLoader factory 格式——无构建步骤、
  无额外运行期依赖，仅用 shell 自带的 `react`）。它按宿主实际声明的插槽注册
  （≥ 0.1.7 用 `plugins.bundle.config`，这样插件列表的卡片点开即见表单；否则退回
  `plugins.row.config`——两者都按「Host 是否提供该命名空间」门控；另有旧的
  `settings.plugin.item`），并在渲染时按宿主实际提供的服务解析表单
  （`configForms` 或 `settingsScope`），因此两者都不是模块的硬依赖。DSH 客户端
  扫描器会在下次启动 profile 时识别新的 `dsh.client` 声明。
- 未组合 settings 服务的部署不受影响：插件继续使用挂载时的合成条目 + schema 默认值。

## 插件页图标

DSH ≥ 0.1.7 会在官方**插件页**为每个插件渲染图标：bundle 卡片 48px、每一行
40px（`@deepseek-ai/dsh-client-ui-plugin-manager` 的 `PackageArtwork`，未声明时
回退到通用占位图）。图标直接来自包清单，所以给出它纯粹是元数据——**不需要改代码、
不需要配置、不需要重启宿主**：

```jsonc
// package.json
{
  "name": "dsh-web-icon-indicator",
  "icon": "icons/plugin.svg"   // 相对 package.json，且必须留在包内
}
```

宿主在**不执行任何插件代码**的前提下读取它（`@deepseek-ai/dsh-app-boot` 的
`readPluginMeta` → `iconOf`）：

| 规则 | 取值 |
| --- | --- |
| 字段 | 顶层 `package.json.icon`（与 `name`/`version` 同级，**不是**放在 `dsh` 下） |
| 路径形式 | 相对清单所在目录；绝对路径、Windows 盘符（`C:\…`）与 URL 都会被拒绝 |
| 包含关系 | 经 `realpath` 解析后必须仍在清单目录内（`..` 越界会被拒绝） |
| 格式 | `.svg` → `image/svg+xml`，`.png` → `image/png`，`.jpg` / `.jpeg` → `image/jpeg`，`.webp` → `image/webp` |
| 大小 | ≤ 256 KiB（`stat` 与实际读到的字节数各校验一次） |
| 传输 | 读成字节后以 base64 `data:` URL 随元数据下发（`PluginLocalizedMeta.icon`） |

> ⚠️ **坏的图标比没有图标更糟。** 任何不合规都不是静默回退，而是**元数据错误**：
> 读取器返回 `meta.error`，宿主把它暴露出来，卡片上会给这个插件打上**问题标签**。
> 所以文件要留在包内（`files` 里已包含 `icons/`），并且必须是独立可用的 SVG——
> 直接用 `icons/base.svg` 是**无效**的，因为它里面的 `#p { fill: __COLOR__ }`
> 占位符并不是颜色。本仓库因此提供预填好的
> [`icons/plugin.svg`](../icons/plugin.svg)（即 `base.svg` 把 `__COLOR__` 换成
> `#1a1a1a`），并在 `test/verify.js` 里把整套约束都断言下来（F62–F65）。

由于图标是从**已安装**的包读取的，本地改动只有在重新安装插件
（`dsh plugin --profile web add <path>`）或发布新版本之后才会生效。

## 实现原理

- Host 插件 + 一个小型浏览器半区：在现有 `webServer` 上注册路由——状态 JSON 端点、静态 `/dsh-web-icon-indicator/base.svg`（鲸鱼模板），以及一个 `tapIndex` 向每个 `index.html` 注入小段浏览器脚本。整套配置就是插件导出的 `Config` schema，DSH settings 服务按 `dsh-web-icon-indicator` entry id 把它投射为实时配置页（见上）。
- 状态按 `agents.list()` 聚合，优先级 `asking > running > done > idle`。每次请求都会执行一次 `reconcile()` 检测 running → idle 的转换，因为 `agent/status` 的 idle 事件在回合结束时并不保证送达。状态端点还会上报 `active`——非待机 agent 数——当该数 **> 1** 时，注入脚本改为渲染占满整帧的数字块（[`demo/badge.html`](../demo/badge.html) 的「满幅数字」通道：圆角色块，填充色与鲸鱼同源的逐帧状态色/特效，白色粗体数字约占图标高度 31%–52%，上限 `99+`），而不是鲸鱼，这样即使在 16px 的固定标签页里也能一眼看出同时有几个 agent 在忙。
- `ask_user_question` 工具调用（通过 `tools/pre-execute` / `tools/result`）把会话置为 `asking`，带可配置的最小保持时长，即使你立刻回答，图标也会保持可见。
- 权限 / **沙箱拦截**等待同样会显示为 `asking`：当 agent 命中沙箱拒绝并请求提权（`sandbox_permissions` + `justification`），或其他工具需要征得同意时，审批服务会先写入一条 `approval/asked` 会话事件并阻塞 agent，直到你做出决定。插件监听 `session/event`（并以实时会话日志的权威折叠作为兜底）在整个等待期间将会话置为 `asking` 状态，收到 `approval/decided` 后清除。
- 状态端点还会携带一个增量字段 `workspaces`（`{ [workspaceId]: { state, since, active } }`，`""` 表示未分组），由持久化的 `workspaceRegistry` 成员关系算出，因此即使分组折叠、会话行未渲染，浏览器也知道每个工作区的聚合状态。注入脚本装饰侧栏行（`[data-row-key^="workspace:"]`）：工作区活跃时，用注入的属性选择器隐藏原生图标并追加一个 `<img>` 帧（与 favicon 共用同一个 `frameFor()`）；无活跃会话时该行完全不改动。宿主没有组合工作区注册表时，该字段整体省略。
- 浏览器脚本每秒轮询 `/dsh-web-icon-status.json`（轮询间隔在注入脚本里固定为 1000 ms，不是配置项），首次获取 `base.svg`，然后每个 `requestAnimationFrame` 周期把 favicon 重建为 `data:image/svg+xml,…` URI——把 `__COLOR__` 占位符替换为状态配置的颜色，并应用该状态配置的特效。状态响应还会携带当前的每状态视觉配置，因此设置保存后约 1 秒内（下一个轮询 tick）即同步到已打开的标签页，无需刷新。浏览器不会播放 SVG favicon 的 CSS 动画，所以一切动画都由 JS 驱动。由于浏览器在**隐藏（后台）标签页会暂停 `requestAnimationFrame`**，轮询还会为动画态补绘一帧按墙钟时间计算的画面——后台标签页保持粗粒度动画（约每 1 秒）而不会冻结，切回前台后恢复满速动画。回到前台时还会通过 `visibilitychange` 立即触发一次状态拉取并重绘——后台定时器会被节流，轮询可能滞后，所以切回标签页的瞬间就能看到最新状态（例如隐藏期间 `done` 保持期已过、图标应退回 `idle`）。轮询还能**扛住 host 重启 / 后端停止**：启动时会把原始 favicon 缓存为离线安全的 `data:`-URI 副本，请求失败时还原该副本（副本未取到则保留最后一帧插件图标）——绝不写回原始的服务端 URL（后端停止时它恰恰不可达，写回正是「图标丢失」的根因）；每个 tick 持续重试，端点恢复后第一个成功轮询即换回实时图标（SPA 原地重连，无需手动刷新）。

### 🗂️ 侧栏工作区文件夹图标

在按工作区分组会话的 DSH 侧栏里（Web 版与 Desktop 桌面版均可用；桌面版没有标签栏，这是桌面版的主要可见效果），每个工作区行平时保持原生文件夹图标；一旦该工作区有活跃会话，文件夹位置就显示 **favicon 同款的一帧**，只按该工作区聚合：

- 鲸鱼：该工作区聚合状态（`asking` > `running` > `done`）的颜色与特效；
- 计数块：该工作区活跃会话 **> 1** 时切换为 favicon 的满幅数字块（上限 `99+`）；
- 没有活跃会话时恢复原生文件夹——包括 `done` 保持期到期之后。

数量口径是**侧栏可见的活跃会话数**：运行中的子 agent 会折叠到父会话，不会重复计数。侧栏的 **未分组（Ungrouped）** 行遵循同样规则。折叠的工作区也能正确显示（宿主按工作区注册表聚合，而不是依赖已渲染的会话行）；hover 时展开箭头仍会像原生文件夹一样替换图标；扁平（不分组）列表没有工作区行，自然不显示。

无需任何配置：沿用同一套每状态颜色/特效/周期与同一套计数渲染；仅当宿主提供工作区注册表时出现（旧宿主与不分组视图保持原生文件夹）。它是对 `[data-row-key^="workspace:"]` 行的尽力而为式 DOM 装饰：若未来侧栏重写改变了这段结构，功能会静默退回原生文件夹，而不会影响 favicon。

## 浏览器支持与已知限制

favicon 本质是一张图片，浏览器不会在标签页 UI 里运行 SVG 自带的 CSS/JS 动画——每一帧都在本插件里由 JavaScript 生成。

| 浏览器 | SVG favicon | 逐帧换色 / 换特效 | 说明 |
| --- | --- | --- | --- |
| Chrome / Edge | ✅ | ✅ 顺滑 | 实时重读 `<link rel=icon>`；`data:` URI 的 SVG 可用。 |
| Firefox | ✅ | ✅ 顺滑 | 对 SVG favicon 支持良好（且会响应其 `prefers-color-scheme`，本插件未使用）。 |
| Safari（macOS） | ✅ 渲染为静态图 | ⚠️ 尽力而为 | 忽略 SVG 内嵌 CSS；favicon 缓存激进。 |
| Safari（iOS） | ✅ 渲染为静态图 | ⚠️ 基本不刷 | 通常需重新访问标签页才刷新。 |

已知限制（截至 Safari 26.3）：

- **favicon 有专属缓存。** Chrome 用 favicon 数据库、Firefox 用 `favicons.sqlite`、**Safari 用系统级图标缓存**——清普通缓存都清不掉，WebKit 甚至会把「无图标」这一状态也缓存起来。这就是改了图标后，已打开的标签页还可能显示旧图标的原因。本插件已通过「给 `base.svg` 与状态端点设置 `Cache-Control: no-store`、请求携带 freshness 参数（`?t=Date.now()`）、每次切换状态时重建 `<link rel=icon>` 节点」来缓解。
- **必须先折叠「按主题配对」的两个 favicon link（DSH ≥ 0.1.7）。** 宿主的 `index.html` 里有**两个** `rel=icon`——`favicon-dark.svg` 对应 `prefers-color-scheme: dark`、`favicon.svg` 对应浅色（0.1.6-alpha.2 及更早只有一个）。浏览器取的是**最后一个 media 命中的已连接 link**，所以只重绘第一个的话，无论会话状态怎么变，标签页始终显示宿主自己的图标。插件现在会在首次绘制前把这一组规范成**唯一一个不带 media 的 link**（保留你当前配色方案对应的那个）。如果你用的是 0.5.2 之前的版本、且标签页图标完全不变化，原因就在这里。折叠之后，深色适配也由插件自己承担：未设置的待机颜色按配色方案解析（浅色 `#1a1a1a` / 深色 `#ffffff`，与宿主那对 favicon 的取向一致），标签页开着时切换配色方案会立即通过重建 `<link>` 节点重绘（Safari 只认被替换的节点）。
- **Safari 渲染 SVG favicon，但忽略其内部 CSS**——不支持 `@media`、`prefers-color-scheme`、CSS 动画。所以所有上色必须烘焙进每一帧的标记（本插件正是这么做的），而不能依赖 CSS 变量。
- **`data:` URI 的 SVG favicon 在 Safari 不可靠**（WebKit bug 236616，仍未关闭；Safari 17.6 复现）。本插件当前每帧都生成 `data:image/svg+xml` URI，因此在 Safari 上标签页图标可能完全不显示——这是最大的已知缺口。
- **Safari 的动态 JS 更新为 hit-or-miss**，可能需要刷新一次；Safari 会「锁定」它首次看到的图标。目前没有保证可靠的、符合规范的手段能在 Safari 中实时更换 favicon。
- **固定标签页图标（`<link rel="mask-icon">`）使用独立缓存**，与普通 favicon 分开；它是靠 `color` 属性着色的**单色剪影**——仅 macOS + 固定标签页、页面加载时读取一次、并非实时。

完整机制与来源（WebKit bugs、Stack Overflow、浏览器工程博客）以及让 Safari 更顺滑变色/切换的推荐路径见 [`docs/safari-favicon-research.md`](./safari-favicon-research.md)。

## 已知限制

- favicon 的 SVG CSS 动画在浏览器标签页 UI 中不会运行——所有特效都由 JavaScript 每帧重建 data-URI 实现，这是零依赖设计的刻意取舍。（主 README 中的动画预览只是演示素材——真实 favicon 的动画始终由 JS 驱动。）
- favicon 行为因浏览器而异，其中 Safari 限制最多——见 [浏览器支持与已知限制](#浏览器支持与已知限制)。
- `base.svg` 模板必须保留 `#p { fill: … }` 规则中的 `__COLOR__` 占位符；浏览器会替换该标记为每帧上色。
- 侧栏工作区文件夹图标是对原生侧栏的 DOM 装饰（该图标没有公开 slot）：依赖稳定的 `data-row-key="workspace:<id>"` 行标记与其第一个子元素的文件夹槽位。未来侧栏结构若改变，会退回未改动的原生文件夹，而不是报错。
- Desktop 桌面版没有浏览器标签栏，不显示标签页 favicon；桌面版主要看侧栏工作区图标和设置页。桌面版的启动注入行在 Host 启动时缓存，安装或更新插件后需要完整重启桌面应用一次。
- 插件运行在 **host** 平面，必须挂载进 profile 的组合配置，不能作为会话级 agent preset。
- 文件读取走 `fs` 服务，以配置的 `iconsDir` 为 `cwd`。请确保该路径在部署环境的沙箱策略下可读。

