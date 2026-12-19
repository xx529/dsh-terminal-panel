# DSH 0.3.0-rc.3 适配审计（dsh-terminal-panel）

> 日期：2026-12-19（Asia/Shanghai）
> 目标：`@deepseek-ai/dsh@0.3.0-rc.3`
> 验证状态：**已在 DSH 0.3.0-rc.3 隔离 profile 实机验证通过（2026-12-19，统一隔离验证第 2 轮，task_mxugp2okc95c96；范围见 §4.1）**；当前 desktop profile 未安装/未修改。
> 基线：仓库 `HEAD=9ec05c8`（tag `v0.1.2` 之后 1 个 docs 提交，工作树 clean 起步）
> 标注：**FACT** = 包源码/元数据/隔离验证报告可核对；**INF** = 由 FACT 推导；**ASSUMPTION** = 未覆盖、需后续实测的项（见 §5）。
> 证据：`/tmp/dsh-rc3-check/`（rc3 `dsh`、`dsh-app-boot`、`dsh-plugin-manager`、`dsh-client-connection`、`dsh-host-webserver`、`dsh-client-ui-conversation`、`dsh-client-ui-slots`、`dsh-client-locale`、`dsh-client-modules`、`dsh-tools`、`dsh-subagent`、`dsh-agent-team`、`dsh-terminal`、`dsh-jobs`、`dsh-shell`、`dsh-agent`、`dsh-session-store`、`dsh-session-title`、`dsh-tool-terminal` 等 0.3.0-rc.3 tarball 解包）；隔离验证报告 `/Users/lzx/Documents/research/2026-12-19-DSH-0.3.0-rc3-8插件隔离验证/report.md`（§二 2.7 / §七 7.1/7.4，证据 `assets/round2/`）；既有评估报告 `/Users/lzx/Documents/research/2026-12-18-dsh-0.3.0-rc4-插件兼容性/report.md`。

## 0. 结论

1. **engines.dsh 已放宽**：`>=0.2.1-rc.2 <0.3.0` → **`>=0.2.1-rc.2 <0.4.0`**（保留原下界；0.3.0-rc.3 预发布与 0.3.0 正式版都通过）。无 `peerDependencies` 需要同步。
2. **发现 1 个报告未指出的必要代码兼容问题**：`connection.requestRejection` 在 0.3.0-rc.3 的 `HostConnectionService` 上**已移除**（0.2.2-rc.3 Desktop 仍保留该兼容方法，所以旧版能跑）。已修复：
   - 路由显式声明 `auth: 'required'`（WebServer 0.3.0 默认即 required）；
   - handler 接收 WebServer 准入后传入的第三参 `peer`，仅接受 `peer.principal.kind === 'owner'`（缺失 401 / 非 owner 403）；
   - 对 0.2.x 保留 `typeof connection.requestRejection === 'function'` 回退，旧版行为不变。
3. **其余 Host/Client 接口静态复核无新增破坏性变更**，无需改 `lib/client.js` 或其它 `lib/host/*.mjs`。
4. **实机验证通过**：**已在 DSH 0.3.0-rc.3 隔离 profile 实机验证通过（2026-12-19，统一隔离验证第 2 轮）**——「终端」页签正常渲染、未认证 401、owner `panel.hello` 200；最小 web profile 未挂载 `terminals` 服务，持久终端采集未覆盖（详见 §4.1 与 §5）。

## 1. 版本门禁（FACT）

- 0.3.0-rc.3 `@deepseek-ai/dsh-app-boot/lib/index.js:1423-1482`：
  - `satisfies(runtimeVersion, range)` = `range.trim() !== "" && semver.satisfies(runtimeVersion, range, { includePrerelease: true })`；
  - `unmetRequirements` 有 `engines.dsh` 时**只由该范围决定**并忽略 `peerDependencies`；
  - `evaluatePluginCompatibility(manifest, exemptions, runtimeVersion)` 返回 `undefined` 表示兼容。
- `@deepseek-ai/dsh-plugin-manager@0.3.0-rc.3/lib/index.js` 的安装/枚举路径同样 import 并调用该 `evaluatePluginCompatibility`（如 :2584、:3341）。
- semver 复算（`includePrerelease: true`，使用本机 `~/.dsh/profiles/desktop/node_modules/semver`）：

| runtime | `>=0.2.1-rc.2 <0.4.0` | `>=0.2.1-rc.2 <0.3.0`（旧） |
|---|---|---|
| 0.2.1-rc.1 | false | false |
| 0.2.1-rc.2 | true | true |
| 0.2.2-rc.3 | true | true |
| **0.3.0-rc.3** | **true** | **true**（仅因 includePrerelease） |
| **0.3.0** | **true** | **false**（本次放宽要解决的正式版拒绝） |
| 0.4.0-rc.1 | true | false |
| 0.4.0 | false | false |

- 备注：在 `includePrerelease: true` 口径下 `<0.4.0` 也会接受 `0.4.0-rc.*`；本轮按报告建议保留 `<0.4.0`（不引入 `-0` 收紧），作为剩余风险记录。
- Node：`dsh@0.3.0-rc.3` `engines.node = ^24.22.3 || >=26.13.1`；插件 `engines.node = ^22.19.0 || >=24.0.0` 包含该范围，无冲突。

## 2. 真实兼容缺陷：认证栅栏（FACT）

- 既有评估报告只按「已知移除 API 清单」扫描，漏掉了 `requestRejection`。本轮直接对照 rc3 包源码发现：
  - `@deepseek-ai/dsh-client-connection@0.3.0-rc.3/src/rpc-host.ts`：`HostConnectionService extends Service`，`super(ctx, 'connection')`；公开成员为 `rpc` / `fetch` / `browserPeer` / `admit` / `createPeer` / `createSharedFetchHandler` 等，**无 `requestRejection`**。
  - 同包 `v0.2.2-rc.2` 升级指南（rc3 包内 `docs/upgrade-guide/v0.2.2-rc.2/connection-page-peer/guide.zh.md`）明确写着移除 `requestRejection`，改用 `admit`；WebServer 路由新增 `auth:'anonymous' | 'required' | 'deny'`，默认 `required`，handler 接收 `(req, res, peer?)`；并说明「直接管理 handler 还必须要求 owner Peer」。
  - 对照本机 Desktop `0.2.2-rc.3` app.asar 内 `dsh-client-connection/lib/index.js` 仍有 `requestRejection(request) { const admission = this.admit(request); ... }` 兼容方法 → 解释为何 0.2.2 适配审计/真机可用，而 0.3.0 会坏（所有请求在旧代码里调用 `connection.requestRejection(...)` 抛 TypeError，被 `route.mjs` 捕获后判 403，面板全不可用）。
- 修复后行为：
  - 0.2.x（`requestRejection` 存在）：仍调用 `connection.requestRejection({ headers })`，保留旧 401 JSON 栅栏。
  - 0.3.0+：`webServer.register({ kind:'exact', path, handler, auth:'required' })` 由 WebServer 在进入 handler 前完成来源/凭据准入；handler 只放行 `peer.principal.kind === 'owner'`，其它返回 403 JSON，缺失 peer 返回 401 JSON。
  - 未认证请求在 0.3.0+ 由 WebServer 直接返回 401 纯文本 `unauthorized`（`Cache-Control: no-store`）；客户端 `lib/client.js` 已按 `response.status === 401/403` 统一处理为 auth 失败。
- 回归测试：`tests/host/assembly.test.mjs` 新增「DSH 0.3.0+ 无 requestRejection 时依赖 WebServer auth:required + owner Peer（0.3.0-rc.3）」覆盖 owner 200 / 缺失 peer 401 / 非 owner 403 / 路由 `auth:'required'`；旧 requestRejection 测试保留。

## 3. 其它接口静态复核（FACT / INF）

- Host 服务/事件（rc3 源码对照，均仍在）：
  - `ctx.webServer.register` 支持 `exact|prefix` 与 `auth`，准入后 handler `(req, res, peer?)`；`ctx.connection` 仍为硬依赖服务。
  - `ctx.shell`（`ShellExecutor`，`super(ctx,'shell')`，`execute`）、`ctx.jobs`（`list/readAt/kill` 签名不变）、`ctx.terminals`（`list/read/kill`，服务名 `terminals`）、`ctx.subagents.listDescendants`、`ctx.agents.get/list`、`ctx.sessions.get`、`ctx.sessionTitle.get(session)`、`ctx.agentTeams.isEnabled/listTasks` 均存在；`agentTeams.tryMembership/listMembers` 已被更早版本移除，但本插件本就特性检测回退 `subagents.listDescendants`，属既有降级非新增破坏。
  - `tools/execute`（waterfall，`(exec,next)`）与 `tools/result`（emit，`(exec,result)`）签名不变；`dsh-scope` 的 `scopeTarget` 仍让未打 scope 的根 ctx 监听器接收全部 agent 事件；`terminal_*` 六个工具仍在 `@deepseek-ai/dsh-tool-terminal` 中经 tools 事件派发。
  - `ctx.get` / `ctx.reflect.get` 在 `@deepseek-ai/cordis@4.2.1` 仍存在（`reflect.ts` `get(name, strict?)`）。
- Client（rc3 源码对照）：
  - `conversation.view` 仍为 `{ kind:'list', scope:'session' }`（`dsh-client-ui-conversation/src/client/apply.ts:402`），`resolveSlotLabel` 仍接受函数 label；`register` 选项仍为 `id/order/label/locale/inject`（`dsh-client-ui-slots/src/client/index.ts`），本插件 `inject: () => ({})` 形态不变。
  - `dsh.client.inject` 两个包 `@deepseek-ai/dsh-client-ui-conversation` / `@deepseek-ai/dsh-client-locale` 在 0.3.0-rc.3 均存在且导出 `./client`；`window.__ModuleLoader__.load({ id, factory(require) })` 形态未变（`dsh-client-modules/src/index.ts:627`）。
  - `ctx.locale.register(ns, dicts)` / `bind(ns)` 未变（`dsh-client-locale`），`zh`/`en` 仍为基线语言，新语言回退 en。
  - React 19 已移除 API 扫描：本插件仅用 `React.createElement` 与 hooks，未使用 `ReactDOM.render`/`findDOMNode`/字符串 ref/函数组件 `defaultProps`/旧 context 等（`grep` 无命中）。
  - DOM 锚点 `[data-conversation-content]`（`ConversationContent.tsx:219`）与 `[data-composer-seat]`（`:210`）仍在；本插件 CSS/查询只用后代选择器与自有 `.tp-*` 类，不使用跨 slot 的直接子元素/`:empty` 选择器，不受 0.3.0 新增 `[data-slot-item]`/`[data-slot-factory]`/`[data-slot-children]` 包裹层影响。
  - 使用的 `--dsw-alias-*` 令牌仍在 `@deepseek-ai/dsh-client-ui-theme@0.3.0-rc.3/src/styles/design-platform.css` 中定义。

## 4. 本地验证

- `npm run verify`：`node --check` 通过；**401 tests / 401 pass / 0 fail / 0 skip**（原 400 + 1 回归）；**smoke 91/91**；exit 0。
- engines 门禁：rc3 `satisfies` 口径复算（上表），并用 rc3 app-boot 源码中的 `evaluatePluginCompatibility` 逻辑核对最终 `package.json`（见执行记录）；`requestRejection` 回退与新 owner Peer 分支均有离线测试。
- **未安装到当前 desktop profile，未改当前 DSH 安装或 `~/.dsh` profile**（隔离验证使用独立临时 DSH_HOME/profile，结束后已清理）。

### 4.1 隔离 profile 实机验证（2026-12-19，统一隔离验证第 2 轮）

来源：`/Users/lzx/Documents/research/2026-12-19-DSH-0.3.0-rc3-8插件隔离验证/report.md`（§二 2.7、§七 7.1/7.4、§7.5/7.7；证据目录 `assets/round2/`，含 `ui-regression.json`、`round2-terminal.png`、`installed-hash-check.log`、`compat-check.log`、`verify-profile-dump-config.yml`）。

- **环境与隔离边界**：临时 Node `v24.22.3` + 临时安装 `@deepseek-ai/dsh@0.3.0-rc.3` + 临时 `DSH_HOME`/`web` profile + 临时 `HOME`/`DSH_AGENTS_HOME` + 无头 Chromium 1440×900；未使用或修改当前 desktop profile、现有 DSH 安装或 `~/.dsh`，临时环境验证后已清理。
- **安装与门禁（通过）**：本仓库工作树经临时 staging `npm pack --ignore-scripts` 以本地 tarball 安装（安装目录与工作树关键文件 SHA-256 对比 `same:true`）；`engines.dsh` 静态复算对 `0.3.0-rc.3`（以及 `0.2.2-rc.3` / `0.3.0-rc.4` / `0.3.0` / `0.3.1`）均 PASS；安装 exit 0，profile **无 `compatibility.json` 豁免**，`--dump-config` 无 `skipping profile bundle`。
- **UI 范围（通过）**：会话视图页签出现「终端」（与对话/群聊/轨迹并列），点击后渲染 `.tp-root`、工具栏、chips（全部/Bash/后台任务/终端/全部会话）、搜索与空态文案「本会话还没有命令行活动」，浏览器控制台无 error；切回对话正常恢复（`ui-regression.json`、`round2-terminal.png`）。
- **鉴权范围（通过）**：`POST /terminal-panel/rpc` 无 cookie → **HTTP 401** 纯文本 `unauthorized`（符合 0.3.0 WebServer `auth:'required'` 语义）；带 owner cookie `{"method":"panel.hello","params":{}}` → **HTTP 200** `{"ok":true,"value":{"protocol":1,...,"capabilities":{"bash":true,"jobs":true,"terminals":false,"tree":true},...}}`。
- **未覆盖范围（不阻塞通过）**：最小 `web` profile 未挂载 `terminals` 服务，`panel.hello` 中 `terminals` 为 `missing-service`，因此**未验证持久终端服务存在时的终端输出采集**；本次 UI 仅验证页签渲染与 0 条活动空态，未构造真实 bash/后台任务/终端活动数据集验证卡片增量、停止与弹窗交互；未覆盖桌面端窗口、暗色主题、多窗口/分屏；验证使用 mock LLM（非真实模型）。

## 5. 剩余风险（实机验证后）

1. **未覆盖能力（待后续可选验证）**：最小 `web` profile 无 `terminals` 服务 → 持久终端输出采集/`terminals:true` 路径未在 rc3 实测；UI 未用真实 bash/job/terminal 活动数据验证卡片/增量/停止/最大化弹窗；未做桌面端窗口、暗色主题、多窗口/分屏压力场景。**ASSUMPTION**：这些路径在 rc3 下与 0.2.x 行为一致（源码 diff 与离线测试支持），需在具备对应服务的真实 profile 中补证。
2. **401 响应形状变化**：0.3.0+ 未认证请求由 WebServer 返回 401 纯文本（0.2.x 为插件 JSON 401）。客户端只读状态码，功能不受影响；但若外部探针/文档脚本解析 JSON body 需按新口径（`docs/install.md` 已更新）。
3. **`<0.4.0` 预发布边界**：`includePrerelease:true` 下 `0.4.0-rc.*` 也满足该范围；沿用报告建议未收紧为 `<0.4.0-0`，若希望 0.4 预发布即被拒可在后续发布前改范围并复验。
4. **legacy 分支仅在 0.2.x 使用**：0.3.0+ 不再走 `requestRejection`；若未来版本重新引入同名方法，会优先走 legacy 分支，需在升级时注意。

## 6. 提交 / 发布记录（2026-12-19）

- 统一隔离验证通过后提交并发布；提交文件：
  - `package.json`（engines.dsh → `>=0.2.1-rc.2 <0.4.0`）
  - `lib/index.js`、`lib/host/route.mjs`（0.3.0 auth 适配）
  - `tests/host/assembly.test.mjs`（+1 回归）
  - `docs/install.md`、`docs/architecture/contract.md`（v12.3 记录与验证口径）
  - `README.md`、`docs/research/terminal-panel-dsh-030-rc3-adaptation-2026-12-19.md`（验证回写）
- 版本 / tag 惯例：仓库既有 `v0.1.0` / `v0.1.1` / `v0.1.2` 均为 annotated tag，且均未改 `package.json` 的 `version`（仍 `0.1.0`；`docs/install.md` 明示属预期），无 CHANGELOG 文件。本轮沿用该先例，**不 bump package.json version**；使用 **annotated tag `v0.1.3`**。
- 提交信息：`fix(host): adapt auth fence for DSH 0.3.0-rc.3 + relax engines`。
