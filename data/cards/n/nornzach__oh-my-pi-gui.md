# nornzach/oh-my-pi-gui

⭐ 221 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/nornzach/oh-my-pi-gui) · [官网](https://nornzach.github.io/oh-my-pi-gui/) · 个人维护 · 中文 README

**为 omp 编码 agent 提供桌面 GUI，管理并行会话与模型**

基于 Electron/React 的桌面应用，为 omp 编码 agent 提供图形界面：多标签并行会话（各自独立 runtime 与 Git worktree）、分屏对比、diff 与工具调用的可视化渲染、内置终端与浏览器视图、Agent Hub 管理、按角色分配模型、本地用量统计与成本核算，以及 MCP 服务器、技能插件、定时任务和 SSH 主机的配置管理。DMG/NSIS/便携包内置 agent runtime，无需单独安装 omp、Bun 或 Node；与 omp TUI 共享 ~/.omp 配置与会话。支持 macOS/Windows/Linux，界面提供英/中/俄三语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多标签并行会话，每个标签独立 sidecar 与 Git worktree
- 模型/Provider 管理：OAuth 或 API key、按角色分配模型
- 内置终端与浏览器视图，可查看或接管 agent 操作
- 本地统计面板：请求、token、成本、缓存与速度

## 适用场景

- 在同一窗口并行运行多个编码 agent 会话并分别审查 diff
- 通过图形界面管理多个模型 provider 与角色分配
- 查看本地 token 用量与成本统计

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A desktop home for parallel coding agents.**
> L19: Built on omp, this Electron desktop app bundles its own agent: **users of the DMG, NSIS, and portable packages do n

## 星数曲线

```mermaid
xychart-beta
    title "nornzach/oh-my-pi-gui 星数(近 25 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 80 --> 233
    line [121, 92, 140, 149, 154, 156, 162, 167, 173, 174, 175, 179, 181, 185, 187, 189, 194, 197, 203, 205, 206, 207, 211, 215, 221]
```

2026-11-02 121 → 2026-12-05 221（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b52217991719` · [字段定义](../../DATASET.md)*
