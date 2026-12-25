# Changelog

## 0.1.4 — 2026-12-26

### 变更

- **DSH 0.3.0-rc.5 兼容声明**：运行宿主实读 `0.3.0-rc.5`，`include:terminal-panel` 行 active，
  client `conversation.view` 的 `terminal-panel` occupant active；上游 rc.5 第 3 轮
  `/terminal-panel/...` 的 `panel.hello` API 冒烟 200。
- `engines.dsh` 显式补 `>=0.3.0-rc.5 <0.4.0` 段：`>=0.2.1-rc.2 <0.4.0 || >=0.3.0-rc.5 <0.4.0`。
  原范围在 DSH 的 `semver.satisfies(..., { includePrerelease: true })` 门禁下已经接受
  `0.3.0-rc.5`；显式补段后默认 semver 语义（npm/pnpm peer 检查等）也接受 rc.5，并留下明确的
  rc.5 支持声明。上界仍 `<0.4.0`，0.2.x 下界保留。
- **版本口径修正**：`package.json` 的 `version` 从长期停留在 `0.1.0` 同步为与 tag 一致的
  `0.1.4`（此前 v0.1.1–v0.1.3 只有 tag 递增）。仅元数据，无运行时行为改动。

更早的版本记录见 README 与 `docs/research/` 下的适配报告。
