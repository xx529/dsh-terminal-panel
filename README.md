# dsh-terminal-panel · 终端

> DSH（DeepSeek Harness）插件：在会话头部新增「终端」View tab，把 **当前会话 + 子代理 + Agent Team 队友** 的
> bash 前台执行、后台任务（jobs）、持久终端（terminals）输出聚合成**只读**的卡片网格面板（v8）。
>
> 仓库：<https://github.com/xx529/dsh-terminal-panel>

**状态：v0.1.0 已由用户确认真机验收通过（2026-10-26，v12 / `fbe8586` / tag `v0.1.0`）；当前发布 `v0.1.4`（2026-12-26，DSH 0.3.0-rc.5 兼容声明；`package.json` version 与 tag 同步为 `0.1.4`）** — 用户在真实 DSH 环境**口头确认整体可用，未逐条提供截图 / Console / Network 证据**；ui-spec A1–A44 的逐条 manual 证据仍缺（对外宣称前需补证）。门禁：**401 tests / 401 pass / 0 fail / 0 skip / 0 todo；smoke 91/91；`npm run verify` exit 0**。
>
> 仓库：<https://github.com/xx529/dsh-terminal-panel> · Tags：[`v0.1.0`](https://github.com/xx529/dsh-terminal-panel/releases/tag/v0.1.0) / [`v0.1.1`](https://github.com/xx529/dsh-terminal-panel/releases/tag/v0.1.1)（当前发布） · 安装/回滚：[`docs/install.md`](docs/install.md)
>
> **DSH 0.2.2-rc.1 适配（2026-11-08）**：无需运行时代码改动。0.2.2 的 14 项开发者破坏性变更本插件均未使用；Host 半端在 0.2.2-rc.1 真机 boot 下路由/`panel.hello`/`panel.poll` 正常（真实升级后 App 路由返回 401 JSON），Client 半端 bundle 200 且 `apply` 实测执行；平台接口新旧 diff 同签名。证据：[`docs/research/terminal-panel-dsh-022-adaptation-2026-11-08.md`](docs/research/terminal-panel-dsh-022-adaptation-2026-11-08.md)。
>
> **DSH 0.3.0-rc.3 适配（2026-12-19）**：`engines.dsh` 放宽为 `>=0.2.1-rc.2 <0.4.0`；Host 认证栅栏迁移为 WebServer `auth:'required'` + owner Peer 校验（0.2.x 保留 `requestRejection` 回退）。**已在 DSH 0.3.0-rc.3 隔离 profile 实机验证通过（2026-12-19，统一隔离验证第 2 轮）**：8 插件同 profile、无版本豁免；「终端」页签与 `tp-root` 正常渲染、无控制台错误，未认证 `POST /terminal-panel/rpc` 返回 401 `unauthorized`，owner cookie 的 `panel.hello` 返回 200。验证范围限制：最小 web profile 未挂 `terminals` 服务（`terminals: missing-service`），持久终端采集未覆盖；UI 仅验证页签/空态渲染，未构造真实 bash/job/terminal 活动数据集，未覆盖桌面窗口/暗色/多窗口。证据：[`docs/research/terminal-panel-dsh-030-rc3-adaptation-2026-12-19.md`](docs/research/terminal-panel-dsh-030-rc3-adaptation-2026-12-19.md)（统一隔离验证报告：`/Users/lzx/Documents/research/2026-12-19-DSH-0.3.0-rc3-8插件隔离验证/report.md`）。
>
> **DSH 0.3.0-rc.5 兼容声明（2026-12-26，v0.1.4）**：运行宿主实读 `0.3.0-rc.5`，`include:terminal-panel` 行 active，client `conversation.view` 的 `terminal-panel` occupant active；上游 rc.5 第 3 轮 `panel.hello` API 冒烟 200。`engines.dsh` 改为 `>=0.2.1-rc.2 <0.4.0 || >=0.3.0-rc.5 <0.4.0`（原范围在 includePrerelease 门禁下已覆盖 rc.5，显式补段让默认 semver 也认可 rc.5）。同时把 `package.json` 的 `version` 从 `0.1.0` 同步为 `0.1.4`。

| 门 | 结果 | 命令 |
|---|---|---|
| 语法自检 | 通过 | `npm run check` |
| 单测 | **401 tests / 401 pass / 0 fail / 0 skip / 0 todo**（`node:test` 零依赖；含 DSH 0.3.0-rc.3 鉴权回归） | `npm test` |
| Host mock 冒烟 | **PASS — 91/91 checks passed**，exit 0 | `npm run smoke` |
| 一键全验 | check → test → smoke，**exit 0** | `npm run verify` |
| 契约 | **v12**（展示字段：description/roleName + P0 会话隔离） | [`docs/architecture/contract.md`](docs/architecture/contract.md) |

> T6 集成审计（commit `ad39516`）：**无 CRITICAL**；HIGH **H1**（Tier2 单 Run livelock）与 MEDIUM **M2**（选择集错配）已由 backend 修复（commit `4bc721e`，含 R1/R2 回归），M1（菜单两项）已裁决不做；LOW L1–L5 见 contract §12.10。

## 真机反馈修复（v7，代码侧已修；整体已由用户确认可用）

2026-10-26 用户真机反馈驱动（5 项缺陷 + scout 补充 2 项显示/状态），Lead 裁决契约 v6→v7（Host = T31，Client = T32）：

| # | 缺陷 | 修复（代码侧） |
|---|---|---|
| 1 | 轮次里有 `terminal_open/send/read`，面板「终端」恒 0 条 | Host **发现链路（v7 纠偏）**：`terminals.list(agent)`（agent PTY）→ `tools/execute` 事件兜底（默认有效）；`terminalController`（侧栏终端注册表）默认关闭、开启时标 `sidebar` 且不与 agent PTY 混排；agent 缺失不再删 Run（`meta-only` + `notice` + tier3 片段），`PollResult.diagnostics` 每帧可查 |
| 2 | 界面每 250ms 跳动 | 入场动画只首挂载播放；工具栏单行不换行；面板填满高度（运行列固定 + 已完成区自适应滚动）；倒计时徽标固定占位；跟随滚动只用容器 `scrollTop`（禁 `scrollIntoView`） |
| 3 | 标题只看得到半截命令 | 标题只显示命令**第一条非空行**（折叠空白、超长 `…`、多行 ` +N 行`），完整命令在 `title` 与输出面板 |
| 3b | 输出区看不到输入 | 输出区顶部新增**输入块**：bash/job 完整 `command`（`$ ` 前缀）；terminal `$ name` + `inputs`（`› ` 前缀）+ 分隔线；空输出仍显示；`notice` 提示行在输入块上方 |
| 4 | 命令结束立刻收起、收起后还在倒计时 | 终态后**先展开 + 倒计时 10s（v7 历史机制，已废弃、不生效）**，到点才折叠（`expanded:false` 且 `deadline:null`），折叠后不再显示倒计时/进度条；新增 `collapseVisual` 纯函数 |
| 5 | 终端 tab 仍显示会话输入框 | 终端 tab 激活时隐藏 composer（优先官方能力；否则 `[data-conversation-content]` + `data-tp-composer-hidden` + CSS 隐藏 `[data-composer-seat]`，找不到锚点静默降级）；失败不影响其它 tab，卸载幂等恢复 |
| 6 | 行内 agent/会话名显示 sessionId 长串 | 显示名按 `sessionTitle → sessions 标题 → team/subagent 名称 → 「当前会话」` 取，空值 `—`；rootAgent 缺失仍能列出队友（`Agent` 无 `name` 字段） |
| 7 | meta-only 列误导（看起来在运行） | 必须显示 `notice` 降级提示、**不显示「运行中」动画**；tier3 片段标注「非实时全量」 |

> 说明：以上为**代码侧修复**；用户已**口头确认整体可用**（2026-10-26，v0.1.0），但本组 A1–A13 的 manual 项**未逐条留证**；逐条对外宣称需补截图/Console/Network 证据。

## 展示层 v8（真机反馈修复，代码侧已修；整体已由用户确认可用）

2026-10-26 展示层重构（契约 v8 / ui-spec v6；Host 协议不变）：

| # | 变更 | 说明 |
|---|---|---|
| 1 | **执行区网格** | 固定宽卡片（默认 352，可拖 280–640）自动换行 + 整体纵向滚动；**横向滑动/横向滚动条/右侧 `›` 溢出按钮作废**（取代 v5 横向列） |
| 2 | **Run 三态** | `running → linger`（终态后滞留 **3s**；v8 原 10s，v11.1 起 3s：倒计时 + 「收起」按钮，hover/focus 暂停）` → completed`（移入已完成分组）；**v7「新终态自动展开分组」删除（替换）** |
| 3 | **会话状态缓存** | 模块级 `SESSION_CACHE`（LRU 4 / TTL 30min）保存 `{view,cursors,revision,savedAt}`；切 tab 回**首屏不空**、游标续传；`retryToken` 变化不清 view |
| 4 | **动画 + 加载态** | 离开执行区 fade+scale ≈180ms + 其余卡片 FLIP 200ms（仅 transform/opacity，`prefers-reduced-motion` 瞬时）；首帧前 skeleton，**loading ≠ 空态**（避免 job-only 抖动） |
| 5 | **Host 一致性补丁** | `panel.poll {resync:true}` 全量重同步（不发 removed）；`removed`/`runs` 同帧互斥（runs 优先，`prune(protect)` 防 job 抖动）；`revision` 回退=服务端重建 → 清 view + resync（不再冻住） |

> 以上为**代码侧修复**；用户已**口头确认整体可用**（2026-10-26，v0.1.0），但 A14–A22 的 manual 项**未逐条留证**；逐条对外宣称需补证据。

## 可达性 / 视觉 v9（真机修复，代码侧已修；整体已由用户确认可用）

2026-10-26 真机反馈驱动的可达性与视觉修订（契约 v9 / ui-spec v7）：

| # | 变更 | 说明 |
|---|---|---|
| 1 | **已完成行独立展开** | 展开由 `view.group.expandedIds` 布尔集合驱动，行头/组头均可点击；已完成行**不再渲染** 10s 倒计时/进度条（v7 历史值，不生效；样式/词典暂留，测试兼容；修复「点不开 + 仍显示 10s 后收起」） |
| 2 | **执行区按行铺满** | CSS flex：`.tp-cell{flex:1 1 var(--tp-card-w,352px);min-width:min(280px,100%);max-width:100%}`，基准 352、拖右缘 280–640、窄容器单列，**无横向滚动**；不计算列数/不做 resize 重算；取代 v8 固定 352 自动换行 |
| 3 | **状态色板** | 进行中黄、已完成绿、失败红（`--dsw-alias-state-{warn,success,error}-primary`）；hover/focus 不改布局尺寸 |
| 4 | **树外 owner terminal 可 live** | tier1 Agent 解析范围扩为 `scopes ∪ terminal ownerSessionId`；树外 owner 命中 live 即读实时输出并清 `notice`（未命中仍 meta-only 可见） |
| 5 | **诊断扩展** | `diagnostics` 增 `agentsService` / `agentsProbe{getOk,sampleIds}` / `terminalOwners{captured,alive,inScope,outOfScope}`，便于真机定位 |

> 以上为**代码侧修复**；用户已**口头确认整体可用**（2026-10-26，v0.1.0），但 A23–A28 的 manual 项**未逐条留证**；逐条对外宣称需补证据。

## 视觉 / 结构 v10（真机修复，代码侧已修；整体已由用户确认可用）

2026-10-26 真机驱动的视觉/结构修订（契约 v10 / ui-spec v8，纯客户端）：

| # | 变更 | 说明 |
|---|---|---|
| 1 | **2px 状态边框** | `.tp-col`/`.tp-row` 生效 2px（旧 1px 仅供旧测试断言）；进行中黄 65%、linger/已完成绿 60%、失败红 65%；hover/focus 用 `inset box-shadow` 视觉加粗、**不改盒尺寸** |
| 2 | **统一卡宽 + grid 铺满** | `repeat(auto-fill,minmax(min(100%,var(--tp-card-w,352px)),1fr))` + gap 12（**禁 auto-fit**）；所有卡等宽、整行铺满、**最后一行单卡不拉伸**；拖右缘 = 统一列宽 280–640；容器 <716px 单列单卡占满（已知边界） |
| 3 | **重排动效替换** | 退场 ghost 改为**渲染期同步派生、插回原槽位**（不再晚一帧追加末尾）；180ms 淡出后其余卡 FLIP 200ms；signature=`activeKey\|exitingKey` 在 layout effect arm；同帧 >2 张跳过 fade；reduced-motion 瞬时 |

> 以上为**代码侧修复**；用户已**口头确认整体可用**（2026-10-26，v0.1.0），但 A29–A33 的 manual 项**未逐条留证**；逐条对外宣称需补证据。

## 会话隔离 v11（P0，代码侧已修；整体已由用户确认可用）

2026-10-26 P0 修复（契约 v11 / ui-spec v9）：Host 单实例单 store 下曾出现跨会话数据泄漏（A 会话能看到 B 的 Runs/终端），修复为**所有帧与存储操作按会话树隔离**：

| # | 变更 | 说明 |
|---|---|---|
| 1 | **Host 帧/存储隔离** | `frameSelection({sessionIds})`、`takeEntries({sessionIds})`、`drainRemoved(sessionIds)`（内部 `Map<runId,owner>`）、`prune(now,{protect,sessionIds})`（每会话配额）、`resync({sessionIds})`、`mergeClientCursors(cursors,sessionIds)`；异会话 Run 不进帧、不消费其增量、不 prune、不 removed |
| 2 | **terminal owner 收紧** | `terminalScopes` **只等于会话树**（v9「树外 owner 升级 live」**作废**）；树外 owner 不展示/不解析，计 `droppedForeignRuns`；`knownSessionIds` 只清理本 root 曾见并离开的 terminal |
| 3 | **诊断** | `diagnostics` 增 `frameSessionId/allowedSessions/scopedRuns/droppedForeignRuns/removedSent`，便于双会话核对 |
| 4 | **客户端纵深防御** | 异会话帧整帧丢弃（限流 warn 一次）；`mergePoll` 不跨会话改写；`SESSION_CACHE_VERSION='v11-1'` + sanitize；切会话清 ghost/timers/FLIP/undo/armed/drag/最大化 |

> 用户已**口头确认整体可用**（2026-10-26，v0.1.0）；A34–A38 的双会话 manual 步骤（`docs/testing/report.md` §16.4）**未逐条留证**，逐条对外宣称需补证据。

## 展示字段 v12（真机反馈，代码侧已修；整体已由用户确认可用）

2026-10-26 真机驱动的展示字段增量（契约 v12 / ui-spec v10，additive）：

| # | 变更 | 说明 |
|---|---|---|
| 1 | **`Run.description?`（bash/job）** | 来自 `tools/execute` 的 `exec.arguments.description`；trim + 空白折叠 + 单行 + **≤200 字符**（代码点、UTF-8 安全），空/非字符串缺省；计入 Tier2，超长走 meta 截断 |
| 2 | **`agent.roleName` 角色 chip** | 主会话=`lead`、队友/子代理=各自名称、未知=`—`；`agent.name`（会话标题）仍用于会话 chip |
| 3 | **标题/搜索规则** | 标题优先 `description` → 命令首行（完整命令仍在输入块与 `title` 悬浮）；搜索覆盖 `description`+`roleName` |

> 用户已**口头确认整体可用**（2026-10-26，v0.1.0）；A39–A41 的 manual 项**未逐条留证**，逐条对外宣称需补证据。

## 快速验证

```bash
npm run check     # node --check lib/index.js && node --check lib/client.js
npm test          # node --test "tests/**/*.test.mjs"（400 用例）
npm run smoke     # node scripts/smoke-host.mjs（91 checks，exit 0）
# 或一次跑完：
npm run verify
```

> 本仓库**不安装依赖**（宿主包由 DSH profile 提供；Node 22.19+）。测试与冒烟均离线可跑。

## 安装 / 发布

### GitHub 安装（推荐，v0.1.1）

```jsonc
// plugin_manager
{ "action": "install_bundle", "target": "github:xx529/dsh-terminal-panel#v0.1.1" }
```

- 可直接覆盖已装的本地 `link:` 依赖；**失败自动回滚** profile `package.json`/`pnpm-lock.yaml`；成功后 `application: restart-required` → **重启 DSH 桌面版 + 刷新页面**。
- 不可变 commit（tag 被移动时）：`github:xx529/dsh-terminal-panel#9f3fed1271150c39af210bdd0e17c79c04ce5a83`
- 升级：把 `#v0.1.1` 换成新 tag 再 `install_bundle` + 重启；回滚/排障见 [`docs/install.md`](docs/install.md) §1.1/§4。
- 版本口径：自 `v0.1.4` 起 `package.json` 的 `version` 与 tag 同步（`0.1.4`）；此前 v0.1.1–v0.1.3 包内 `version` 仍显示 `0.1.0`，属历史口径。

### 本地开发模式（link:，可选）

`plugin_manager({ action: 'install_bundle', target: '/Users/lzx/Documents/GitHub/dsh-terminal-panel' })` ——
写 `link:` 依赖、`node_modules` 为 symlink，改代码生效快；**不是发布安装**（测的是工作树而非打包件）。

### 一键脚本（两种来源：GitHub 生产 / 本地 link 开发）

推送 + 安装 + 回滚一条命令；默认仍是 **link 开发模式**，`--from-git` 切 **GitHub spec 生产模式**：

```bash
./deploy/publish-and-install.sh --dry-run                    # 看计划（打印来源/spec，不改文件）
./deploy/publish-and-install.sh --from-git v0.1.1            # 生产：GitHub spec（需联网；装后重启）
./deploy/publish-and-install.sh --no-push                    # 开发：默认 link:（symlink，离线可装）
./deploy/publish-and-install.sh --rollback --to-link         # 回滚并切回 link 开发模式
./deploy/publish-and-install.sh --timeout 300                # 安装/pnpm 超时放宽（默认 120s，超时 exit 6）
```

- **`--from-git [ref]`**：`github:xx529/dsh-terminal-panel#<ref>`（ref 默认 `v0.1.1`，可 tag/commit/branch）；**需联网**；`node_modules` 为实体目录；安装失败/超时**自动恢复安装前 `package.json`+`pnpm-lock.yaml`**（exit 5 安装失败 / exit 6 超时）。
- **`--rollback --to-link`**（别名 `--from-link`）：从 git 模式切回 link 开发模式；`--rollback` 单独用 = 恢复备份 + 移出 bundles。
- 超时三路降级 GNU `timeout`→`gtimeout`→`perl alarm`；完整选项/校验/退出码见 [`docs/install.md`](docs/install.md) §1.3，spec 依据 [`docs/research/terminal-panel-github-install-2026-10-27.md`](docs/research/terminal-panel-github-install-2026-10-27.md)。

## 链接

- 设计规格（v10.2，验收基线）：[`docs/design/ui-spec.md`](docs/design/ui-spec.md)
- 设计图（A–F 六板）：[`.figma/assets/e7b0e68d-51fe-4f9a-9247-0698ba78ee0d/`](.figma/assets/e7b0e68d-51fe-4f9a-9247-0698ba78ee0d/)
- Figma 原型恢复指南：[`docs/design/figma-restore.md`](docs/design/figma-restore.md)（本地可导入资产见 [`docs/design/figma-export/`](docs/design/figma-export/)）
- 架构与接口契约（v12）：[`docs/architecture/contract.md`](docs/architecture/contract.md)
- 验收矩阵：[`docs/testing/acceptance-matrix.md`](docs/testing/acceptance-matrix.md)
- 测试报告（T5 基线 236；v12 回归后 400，以 tester T69 最终报告为准）：[`docs/testing/report.md`](docs/testing/report.md)
- 集成报告（T6，已完成）：[`docs/testing/integration-report.md`](docs/testing/integration-report.md)（commit `ad39516`；H1/M2 已修复于 `4bc721e`）
- 取证报告（scout T1）：[`docs/research/dsh-plugin-apis.md`](docs/research/dsh-plugin-apis.md)
- 安装 / 生效 / 验证 / 回滚：[`docs/install.md`](docs/install.md)
- 复盘（T4 结构性调整）：[`docs/retro/2026-10-26-bash-live-source.md`](docs/retro/2026-10-26-bash-live-source.md)
- 许可证：[`LICENSE`](LICENSE)（MIT）
- 项目级 agent 指引见 [`AGENTS.md`](AGENTS.md)；一键发布+安装见 [`deploy/publish-and-install.sh`](deploy/publish-and-install.sh)。

## 功能一览（验收基线 = ui-spec v5 + 本 README「已知限制」）

| 能力 | 说明 |
|---|---|
| 集成方式 | 客户端 Slot `conversation.view`（`id: terminal-panel`，`order: 30`），复用内建 tab 样式，不自绘 tab |
| 进行中列表 | 每个 Run 一列，横向排列；超出左右滚动（滚动条 + `›` + 剩余数角标） |
| 列宽 | 默认 352，可拖 280–640，双击右缘复位，按会话记忆 |
| agent 归属 | 列头 `类型标签 + agent chip`；子代理蓝、队友琥珀、当前会话无竖条 |
| 已完成 | 32px 紧凑行，分组默认折叠；展开由 `expandedIds` 驱动（无倒计时/进度条，样式暂留测试兼容） |
| 跟随 | 默认贴底；输出区滚轮只滚自身；上翻暂停并提示「N 条新输出 ↓」，回底自动恢复 |
| 筛选 | 类型 chips（带全局计数）+ 会话范围多选（默认全部会话）+ 命令/输出即时搜索 |
| 最大化 | `⤢` 打开 980×600 只读弹窗（Esc/✕ 关闭，可停止/复制全部） |
| 只读 | 不注入键盘、不 `startSend`；唯一的写操作是「停止」（两击确认） |
| 数据源 | 后台任务 `ctx.jobs`（增量）、持久终端**三级发现**（`terminals.list` → `terminalController.list` → `tools/execute` 事件；无 Agent 时 meta-only + notice）、前台 bash `tools/execute` + `tools/result`（终态） |

## 已知限制（已裁决，见 contract §12 + v4/v5 附录）

1. **Tab 没有角标**：内建 tab 渲染只读 `label`，无 badge API。运行中数量显示在面板工具栏（「N 个进行中 · M 条记录 · K 个会话」）。
2. **持久终端不是 xterm 屏幕帧**：平台模块表不含 xterm 且禁止装依赖 → 终端以「剥离 ANSI 的等宽文本流」呈现；**全屏 TUI（vim / htop / less）会退化为文本流**，不是屏幕重绘。
3. **前台 bash 过程输出不可得（final-only）**：第三方拿不到 `ShellExecution` 句柄，该类 Run 标「仅终态」、停止按钮禁用；`availability.bashLive` 需真机安装后确认（mock 环境下 tee 不可用属预期）。需要实时输出时请让 agent 用后台 job（`ctx.jobs` 天然增量）。
4. **默认会话范围 = 全部会话**（ui-spec §4 与 A 板冲突，按 A 板裁决）。
5. **插件不接管输入**：不向 PTY 写任何输入；唯一写操作是用户点「停止」。
6. **跨会话聚合待真机验证**（scout U6）：服务语义允许按 owner 围栏读取，本机未实测；失败时按来源降级（chip 置灰 + 原因），不影响面板主体。
7. **`⋯` 菜单只有 3 项**（复制命令 / 复制输出 / 固定展开）：ui-spec §3.7 的「在对话中定位」「在终端中打开（仅终端）」**本期不做**（Run 契约无 `turn/message` 引用；插件不接管宿主终端面板），替代见 contract §12.8。已知差异 L1–L5 见 contract §12.10。
8. **非 live root 会话降级**：传入的 sessionId 无 live Agent 时返回**降级帧**（ok:true、树仅 root、`availability.tree.available=false`、空 runs），不是 `session-not-found`（仅语法非法才 coded 错误；contract v4 附录）。
9. **terminal 的 `truncated`** 表示「该会话输出未完整覆盖（scrollback 裁剪或窗口未及最旧行）」，**不是分页未取完**；client 不得据此循环翻页（contract v4 附录）。
10. **terminal 无 Agent 时只能看元信息（v7）**：默认走 `tools/execute` 事件兜底（`terminalController` 是侧栏终端注册表、默认关闭），`outputMode:'meta-only'` + `notice`，读不到连续实时输出（tier3 片段非全量）、停止不可用；但**不再静默 0 条**（诊断字段见 contract §7.2）。
11. **composer 隐藏是 best-effort（v7）**：优先官方能力，否则 `[data-conversation-content]` 标记 + CSS（找不到锚点才 body 兜底/静默降级）；宿主 DOM 变更可能失效（其它 tab 不受影响）。
12. **v7 真机 5 项修复已代码侧完成，并随 v0.1.0 由用户口头确认整体可用**（2026-10-26；逐条 manual 证据仍缺）；ui-spec §9 的 A1–A13 为验收条目（部分 manual）。
18. **v12.2（微）移除动画（不是缺陷）**：退场 ghost 改绝对浮层不占位，单次移除只触发一次 FLIP；同帧 ≤8 淡出、>8 直接移除；reduced-motion 瞬时。
17. **v12 新增展示字段（不是缺陷）**：bash/job 可显示工具 description 作为标题；agent chip 主标签为角色名（主会话 lead）；搜索额外命中 description/角色名。
18. **v11 行为变更（不是缺陷）**：树外 owner 的 terminal 不再展示（v9 升级 live 作废；可靠血缘放开为 v12 未来项）；切会话会清瞬时态并重建 view（缓存+resync 恢复首屏）。
17. **v10 行为变更（不是缺陷）**：状态边框生效 2px；执行区改 CSS grid 统一列宽（最后一行单卡不拉伸；容器 <716px 单列单卡占满）；拖右缘只调统一列宽；重排为同步 ghost+FLIP。
16. **v9 行为变更（不是缺陷）**：已完成行独立展开且无倒计时；执行区按行铺满；状态色黄/绿/红；树外 owner terminal 可升级 live。
15. **v8 行为变更（不是缺陷）**：横向滑动/溢出按钮已废弃（改网格换行）；终态不再自动展开已完成分组（改 linger 3s + 收起按钮；v11.1 起）；切 tab 依赖 LRU 4/TTL 30min 会话缓存（第 5 个会话不保证首屏不空）。terminal 可见性只对**部署后新发生**的 `terminal_*` 判定（历史/已卸载 owner 的 pty 不可回读，不计缺陷）。

## 目录结构

```
.
├── LICENSE                      # MIT（2026，xx529）
├── package.json                 # 双端 bundle 清单（dsh.bundle.patch + dsh.client + manifestVersion）+ 脚本
├── cordis.patch.yml             # Host 行走线（- insert: { id: terminal-panel, name: dsh-terminal-panel }）
├── icon.svg                     # Plugin Manager 图标（原创终端字形，16/24px 可读）
├── locale/{zh,en}.json          # Plugin Manager 展示元数据（meta.title / meta.description）
├── docs/
│   ├── design/ui-spec.md        # v10.2 设计规格（验收基线 + A1–A44）
│   ├── architecture/contract.md # 双端契约（v12）
│   ├── research/dsh-plugin-apis.md # scout T1 取证（契约事实来源）
│   ├── research/terminal-panel-followup-2026-10-26.md # v7 真机缺陷取证（若存在）
│   ├── testing/acceptance-matrix.md # 验收矩阵
│   ├── testing/report.md        # 测试报告（T5 基线 236 → v12 400，覆盖说明）
│   ├── testing/integration-report.md # 集成报告（T6，已完成 ad39516）
│   ├── retro/2026-10-26-bash-live-source.md # T4 触发复盘（closed）
│   └── install.md               # 安装 / 生效 / 验证 / 回滚（证据版）
├── lib/
│   ├── index.js                 # [backend] Host 半端入口（ESM）
│   ├── host/*.mjs               # [backend] 采集器 + 纯逻辑（13 个模块，node:test 直接 import）
│   ├── client.js                # [frontend] Client 半端（单文件 classic script，≈3,000 行）
│   └── client/**                # [frontend] 可选纯函数（不 import React）
├── scripts/smoke-host.mjs       # [backend] mock ctx 冒烟（91 checks）
└── tests/                       # [tester] *.test.mjs（host / client / e2e）+ helpers
```

## 许可

MIT License，Copyright (c) 2026 **xx529** — 全文见 [`LICENSE`](LICENSE)。
