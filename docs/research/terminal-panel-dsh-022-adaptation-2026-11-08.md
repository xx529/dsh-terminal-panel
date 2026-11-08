# DSH 0.2.2-rc.1 适配审计（dsh-terminal-panel）

> 角色：Lead 适配审计（只读取证 + 同版本真机 boot 验证）。
> 审计日期：2026-11-08。
> 目标环境：**DSH Desktop `0.2.2-rc.1`**（`/Applications/DeepSeek Harness.app/Contents/Resources/runtime/primary-runtime/runtime.json` → `desktopVersion: "0.2.2-rc.1"`；`app.asar/dsh/package.json` → `@deepseek-ai/dsh-desktop-runtime@0.2.2-rc.1`）。
> 基线：上一轮取证为 `0.2.1-rc.2`（`docs/research/dsh-plugin-apis.md`）。本文件只记录 0.2.2-rc.1 的增量结论，不重写旧取证。
> 标注：**FACT** = 有可定位证据/可复现命令；**INF** = 由 FACT 推导；**ASSUMPTION** = 未验证（写清验证方式）。
> 仓库状态：`HEAD=359aa3c`（tag `v0.1.2` 之后 1 个 docs 提交，工作树 clean）。

---

## 0. 结论速览

| 结论 | 摘要 |
|---|---|
| **代码适配** | **无需运行时代码改动**。0.2.2-rc.1 的开发者相关破坏性变更（release notes 共 14 项）本插件**一项都未使用**。 |
| **Host 半端** | 在 **0.2.2-rc.1 真机 boot** 下加载成功：`POST /terminal-panel/rpc` 返回 `401 JSON`（路由已注册），`panel.hello` / `panel.poll` 返回 `200 {"ok":true}`，诊断字段完整。真实运行中的升级后 App（`127.0.0.1:60392`）同样返回 `401 JSON`（对照未知路由 `405`）。 |
| **Client 半端** | 客户端 module graph 含 `dsh-terminal-panel`（`inject`/`immediately` 均被识别），bundle HTTP 200；Chrome 157 headless（CDP）实测 **无 console error / 无 exception**，插件样式 `style[data-plugin-css="dsh-terminal-panel/panel.css"]` 已注入（28,491 bytes）→ `apply` 正常执行。 |
| **兼容性门禁** | `engines.dsh: ">=0.2.1-rc.2 <0.3.0"` 在 0.2.2-rc.1 上**通过**：门禁实现用 `semver.satisfies(version, range, { includePrerelease: true })`（`dsh-app-boot/lib/index.js:1085-1087`、`1129`）。注意：**默认 semver 语义下该范围不含 0.2.2-rc.1**（预发布版本规则），但官方门禁口径是 `includePrerelease: true`，实测为 true。 |
| **已知边界（非回归）** | `terminals` 服务在 `@deepseek-ai/dsh-experimental-terminal-bundle` 的 `cordis:group` 内 `isolate: { terminals: true }` → 根 ctx `get('terminals')` 为 undefined；该 patch 在 **0.2.1-rc.2 与 0.2.2-rc.1 完全相同**，插件按契约 §14 走 `tools/execute` 事件兜底，不是 0.2.2 回归。 |
| **可选增强（非必需）** | 0.2.2 新增 ja/es/fr/de/ru/pt 六种界面语言；本插件词典只有 zh/en，新语言下走 en 回退（locale 运行时语义未变）。是否补词典属产品增强，不是适配缺陷。 |

---

## 1. 平台基线取证（FACT）

| 事实 | 证据 |
|---|---|
| 桌面 App 版本 `0.2.2-rc.1` | `runtime/primary-runtime/runtime.json` → `{"desktopVersion":"0.2.2-rc.1",...}` |
| 平台包全部 `0.2.2-rc.1` | `app.asar/dsh/package.json`（`@deepseek-ai/dsh-desktop-runtime@0.2.2-rc.1`，dependencies 中 `@deepseek-ai/dsh*` 均为 `0.2.2-rc.1`） |
| Cordis 升级 | release notes：Cordis Core `4.1.0`、Loader `1.1.0`、Include `1.1.0`（`@deepseek-ai/cordis@4.1.0` 出现在 desktop-runtime dependencies） |
| Node 运行时 | App 自带 `runtime/primary-runtime/dependencies/node`（Node `24.21.0`，见 `runtime/versions.json`）；release notes 要求 DSH 最低 Node **24.9** |

取证命令（只读 asar，不解包）：

```bash
cat "/Applications/DeepSeek Harness.app/Contents/Resources/runtime/primary-runtime/runtime.json"
# 读取 asar 内 package.json（node 脚本，见 §8）
node -e "const p=require('/tmp/dsh022/@deepseek-ai/dsh/package.json'); console.log(p.version)"
```

---

## 2. 0.2.2-rc.1 release notes ↔ 本插件逐项对照（FACT）

来源：<https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.2-rc.1>（开发者相关破坏性/迁移项）。

| # | 0.2.2 变更 | 本插件是否使用 | 结论 |
|---|---|---|---|
| 1 | `agent/request` 不再允许改路由，插件改用 `agent.model` | 未监听 `agent/request`，不选模型 | 不适用 |
| 2 | 工具按步骤条件启用：插件需迁移 `tools.resolve/executable` 与提示词组装接口 | 只旁路监听 `tools/execute` / `tools/result`，不注册工具、不调 `tools.resolve` | 不适用 |
| 3 | 旧 `tools.mode` / `DSH_TOOLS_MODE` 迁移为 native/PTC executor 插件 | 不读写 `tools.mode`，不读环境变量 | 不适用 |
| 4 | 原生与 PTC 工具执行拆为 Agent 作用域插件 | 事件仍由 `dsh-tools` 统一派发（§5） | 不适用 |
| 5 | PTC Node 控制通道改用 birpc；SSH 协议 2→3 | 不使用 PTC / SSH helper | 不适用 |
| 6 | PTC 取消返回 `ABORTED` | 不使用 PTC | 不适用 |
| 7 | Session Projection 注册改异步 | 不注册 projection | 不适用 |
| 8 | 新增独立 Session API（快照/订阅） | 只用 `sessions.get(id)` 与 `sessionTitle`（均未变，§5） | 不适用 |
| 9 | 官方 bundle 列表改由 `dsh-official-bundles` 导出（仅自定义集成） | 插件只声明 `dsh.bundle.patch` / `dsh.client` | 不适用 |
| 10 | Node 最低 24.9 | 插件 `engines.node: ^22.19.0 \|\| >=24.0.0`，宿主运行时 Node 24.21 满足；插件无更高 Node 特性依赖 | 通过 |
| 11 | pi-ai 1.3.0 请求头/容量变化 | 不直接调用 pi-ai | 不适用 |
| 12 | 插件设置页可提供导航图标 | 不注册设置页 | 不适用 |
| 13 | 「Git 工作树」并入新 bundle（需手动移除旧 bundle） | 与本插件无关 | 不适用 |
| 14 | 「自定义插件市场」更名「自定义插件索引」 | 与本插件无关 | 不适用 |

---

## 3. 兼容性门禁实测（FACT）

插件声明：`package.json` → `engines: { "dsh": ">=0.2.1-rc.2 <0.3.0" }`。

门禁实现（`app.asar` 内 `@deepseek-ai/dsh-app-boot/lib/index.js`）：

```js
function satisfies(runtimeVersion, range) {
    return range.trim() !== "" && semver.satisfies(runtimeVersion, range, { includePrerelease: true });
}
```

实测（node + npm 自带 semver）：

```text
>=0.2.1-rc.2 <0.3.0 | includePrerelease=true => 0.2.2-rc.1: true
>=0.2.1-rc.2 <0.3.0 | 默认语义              => 0.2.2-rc.1: false   ← 预发布规则，仅说明为何必须依赖门禁口径
```

最强证据：**真实运行中的升级后 App 已把本插件（已安装 `v0.1.2`）加载起来**（§4.1），说明安装/启动兼容性门禁实际放行。

---

## 4. 真机 boot 验证（Host 半端，FACT）

### 4.1 真实升级后 App（生产路径）

```bash
# 已安装插件 = v0.1.2（~/.dsh/profiles/desktop/package.json）
curl -s -i -X POST -H 'content-type: application/json' \
  --data '{"method":"panel.hello","params":{}}' \
  http://127.0.0.1:60392/terminal-panel/rpc
# → HTTP/1.1 401 Unauthorized, application/json
#   {"ok":false,"error":{"code":"unauthorized","message":"request rejected by the host connection fence"}}
# 对照：未知路由
curl -s -i -X POST --data '{}' http://127.0.0.1:60392/definitely-not-a-route/rpc
# → HTTP/1.1 405 Method Not Allowed, allow: GET, HEAD（空 body = 路由缺失）
```

判据符合 contract §13：**401 JSON = 路由存在（插件 Host 半端 active）**；405 空 body = 路由缺失。

### 4.2 同版本隔离 boot（本地仓库代码 + 官方 App 运行时）

用官方 `dsh-desktop-host` CLI + 独立 `DSH_HOME` 启动同版本（0.2.2-rc.1）host，`link:` 本地仓库为 bundle：

```bash
# 组合（--dump-config 可见 - id: terminal-panel / name: dsh-terminal-panel）
DSH_HOME=/tmp/dshv ELECTRON_RUN_AS_NODE=1 \
  "/Applications/DeepSeek Harness.app/Contents/MacOS/DeepSeek Harness" --expose-internals \
  "/Applications/DeepSeek Harness.app/Contents/Resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-desktop-host/lib/cli.js" \
  --profile tp --dump-config
# boot（隔离 home，不碰真实 profile/会话）
DSH_HOME=/tmp/dshv ... --profile tp --no-open --port 19501
# 输出：dsh web: http://127.0.0.1:19501/?token=<token>
```

`panel.hello`（带 cookie，FACT 原文）：

```json
{"ok":true,"value":{"protocol":1,"hostTime":1794151452368,
 "capabilities":{"bash":true,"jobs":true,"terminals":false,"tree":true},
 "limits":{"maxFrameBytes":65536,"maxRuns":32,"pollHintMs":250},
 "availability":{"bash":{"available":true},
  "bashLive":{"available":false,"reason":"no-shell-handle","code":"error"},
  "jobs":{"available":true},
  "terminals":{"available":false,"reason":"terminals unavailable","code":"missing-service"},
  "tree":{"available":true}}}}
```

`panel.poll` 返回 `{"ok":true,"value":{"protocol":1,...}}`，`diagnostics` 每帧完整（`agentsService:true`、`agentsAccess:"get"`、`terminalOwners`、`tier1Terminals` 等字段齐全，无异常）。

> `terminals:false` 的原因见 §6：终端服务被 `cordis:group` isolate 在子上下文；该行为 **0.2.1-rc.2 相同**，不是 0.2.2 回归。插件按契约降级（`tools/execute` 事件兜底）。

---

## 5. Client 半端运行时验证（Chrome CDP，FACT）

同版本 host 首页的 `__DSH_BOOT__` 条目（原文）：

```json
{"id":"dsh-terminal-panel","url":"plugins/??dsh-terminal-panel/client.js&rev=8c6729adc8bd",
 "rev":"8c6729adc8bd",
 "inject":["@deepseek-ai/dsh-client-ui-conversation","@deepseek-ai/dsh-client-locale"],
 "immediately":true}
```

- bundle 取回：`GET plugins/??dsh-terminal-panel/client.js&rev=...` → **200，216,834 bytes**（= 仓库 `lib/client.js` + 平台追加的 sourceMappingURL，逐字节一致）。
- Chrome 157 headless + CDP 实测（`Page.navigate` 到带 token 的首页，等 22s）：
  - `Runtime.exceptionThrown` / `console.error`：**0 条**；
  - `document.querySelectorAll('style[data-plugin-css="dsh-terminal-panel/panel.css"]')` **命中 1 条，28,491 bytes**（`.tp-root` 等规则在）→ **`apply` 已执行、`ctx.effect(insertStyle)` 生效**；
  - 首页共 157 个 `style[data-plugin-css]`（平台 CSS + 本插件），插件条目包含在合并 bundle `plugins/??...dsh-terminal-panel/client.js...` 的 200 响应里。

未验证项（ASSUMPTION，验证方式）：**真实会话内点开「终端」tab 的视觉交互**。需在带 live Agent 的会话里人工/浏览器复验（本审计的隔离 home 无模型凭据，无法起真实会话）。依据：`conversation.view` 声明/渲染点、slot 类型与运行时实现在新旧版本**逐字节相同**（§6），`apply` 已实测执行，故风险低。

---

## 6. 关键 API 面 diff 结论（0.2.1-rc.2 → 0.2.2-rc.1，FACT）

对 npm 上两版同名平台包做 diff（旧 `0.2.1-rc.2` / 新 `0.2.2-rc.1`，同包同文件）：

| 依赖面 | diff 结果 | 对本插件 |
|---|---|---|
| `dsh-host-webserver` | `register()` 实现 diff 为空；README 仅**新增** `resource` route（GET/HEAD）与 `index-inject(peer)`，无删除 | 本插件用 `kind:'exact'` handler，不变 |
| `dsh-client-connection` | `lib/index.js` **逐字节相同**（含 `requestRejection`/`admit`） | 认证栅栏不变 |
| `dsh-client-ui-slots` | `lib/index.js` diff 为空；`lib/types/*.d.ts` diff 为空 | `ctx.slots.register/inject` 不变 |
| `dsh-client-ui-renderer` | `lib` diff 为空 | 渲染器不变 |
| `dsh-client-ui-conversation` | `conversation.view` 声明/渲染点一致（新 `20707`/`22867` ↔ 旧 `17946`/`19798`：`{kind:'list',scope:'session'}`、`renderSlot("conversation.view",{inspectCall,viewRequest,openView,completeViewRequest},{only})`）；新增 `conversation.session.header.views.actions`（More 菜单，纯新增） | tab 注册与 props 不变 |
| `dsh-client-locale` | 运行时 `register/bind` 语义不变（源码 diff 仅注释）；新增 6 种语言，`zh/en` 仍为基础必需 | zh/en 词典继续可用（其它语言回退 en） |
| `dsh-shell` / `dsh-shell-env` | types/README diff 为空 | `ctx.shell.execute` 包装契约不变 |
| `dsh-terminal` / `dsh-terminal-bash` | types/README diff 为空 | `terminals.read/list` 语义不变 |
| `dsh-jobs` / `dsh-jobs-local` | types/README diff 为空（`readAt`/`list` 不变） | jobs 采集不变 |
| `dsh-subagent` | `listDescendants` 签名与 `SubagentDescendantListEntry`（`list-children.d.ts`）**相同** | 会话树不变 |
| `dsh-experimental-agent-team` | `listMembers(agent): TeamMemberView[]` 相同 | 队友不变 |
| `dsh-agent` / `dsh-session` / `dsh-session-title` | 只用 `agents.get` / `sessions.get` / `sessionTitle.get`，均保留；`dsh-session` 变化集中在「创建/宣告时序」文档语义 | 不影响只读查询 |
| `dsh-tool-terminal` | `lib/index.js` **654 行逐字节相同**（`terminal_open/send/read/list` 工具与渲染文本不变） | 事件兜底解析不变 |
| `dsh-tools` | 内部拆分为 `pipeline/contracts/executor/events`，但 `tools/execute`（pipeline `242` 行）与 `tools/result`（`348` 行）事件**参数与派发方式不变**；`ToolExecutionInput` 仅**新增可选** `toolSet` | 旁路监听不变 |
| `dsh-scope` | `scopeTarget` 实现**逐字节相同**（`lib/index.js:327-338`）：未打 tag 的根 ctx 监听器放行 | 根 ctx 能收到全部 Agent 的工具事件 |
| `dsh-client-ui-theme` | 令牌 **107 → 114，只增不减**（新增 illustration 6 + `state-done-primary`） | 本插件用到的 16 个令牌仍在 |
| `data-composer-seat` / `data-conversation-content` | 新 `dsh-client-ui-conversation/lib/client.js:20595/20602` 仍在 | composer 隐藏锚点不变 |

> 结论：本插件使用的**每个平台接口**在 0.2.2-rc.1 中都保持同签名/同语义；新增能力均为可选扩展。

---

## 7. 复现步骤（精简）

```bash
# 1) 解包 asar 内平台包（只读；baseOffset = 8 + u32@4）
#    见本次审计脚本；重点文件：
#    app.asar/dsh/node_modules/@deepseek-ai/dsh-app-boot/lib/index.js
#    app.asar/dsh/node_modules/@deepseek-ai/dsh-tools/lib/pipeline.js
#    app.asar/dsh/node_modules/@deepseek-ai/dsh-client-ui-conversation/lib/client.js

# 2) 同版本隔离 boot
DSH_HOME=/tmp/dshv ELECTRON_RUN_AS_NODE=1 \
  "/Applications/DeepSeek Harness.app/Contents/MacOS/DeepSeek Harness" --expose-internals \
  "/Applications/DeepSeek Harness.app/Contents/Resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-desktop-host/lib/cli.js" \
  --profile tp --no-open --port 19501

# 3) 路由存在性（401 JSON = 存在；405 空 body = 缺失）
curl -s -i -X POST -H 'content-type: application/json' \
  --data '{"method":"panel.hello","params":{}}' http://127.0.0.1:19501/terminal-panel/rpc

# 4) 客户端运行时（Chrome headless + CDP）
#    校验：style[data-plugin-css="dsh-terminal-panel/panel.css"] 存在且含 .tp-root；
#    Runtime.exceptionThrown / console.error 为 0；boot entry 含 dsh-terminal-panel。
```

---

## 8. 审计脚本备注（便于复核）

- asar 读取：`baseOffset = 8 + uint32LE@4`（不是 `16 + uint32LE@12`；后者会整体偏移 2 字节）。
- 临时测试 profile 位于 `/tmp/dshv/profiles/tp`（`package.json` 用 `link:` 指向本仓库，bundle 列表：`dsh-base` / `dsh-web-app` / `dsh-experimental-terminal-bundle` / `dsh-experimental-agent-team-profile` / `dsh-experimental-session-titles-bundle` / `dsh-terminal-panel`）。
- 审计结束后已停止测试 host / Chrome 实例；未改动真实 `~/.dsh` profile 与仓库代码。
