# nornzach/oh-my-pi-gui

⭐ 228 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/nornzach/oh-my-pi-gui) · [官网](https://nornzach.github.io/oh-my-pi-gui/) · 个人维护 · 中文 README

**omp 编码 agent 的桌面 GUI：并行会话与可视化管理**

基于 omp 构建的 Electron 桌面应用，为编码 agent 提供图形界面：多标签并行会话（各自独立 sidecar 与 Git worktree）、分屏对比、diff 与工具调用的专用渲染器、内置终端与浏览器视图、模型与 provider 管理、本地用量统计仪表盘、MCP 服务器管理、定时任务与 Relay 协作。DMG/NSIS/便携包内置 agent 运行时，无需单独安装 omp、Bun 或 Node；仍需用户自配凭证及 Git、OpenSSH、MCP 等外部工具。与 TUI 共享 `~/.omp` 配置与会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行会话：多标签独立 sidecar，配合 Git worktree 隔离改动
- 可视化执行：diff、Bash、grep、任务调用的专用渲染器，含内置终端与浏览器
- Provider 管理：OAuth/API key 登录，从 OpenAI/Anthropic 兼容端点拉取模型列表
- 本地统计仪表盘：请求数、token、成本、缓存与速度指标

## 适用场景

- 同时运行多个编码 agent 会话并分屏检查各自的改动
- 图形化管理模型、provider 与 agent 角色分配
- 本地统计查看 token 用量与成本
- 通过 Relay 与他人共享只读或可编辑会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A desktop home for parallel coding agents.**
> L12: Electron
> L21: Built on omp, this Electron desktop app bundles its own agent: **users of the DMG, NSIS, and portable packages do n

## 星数曲线

```mermaid
xychart-beta
    title "nornzach/oh-my-pi-gui 星数(近 25 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 142 --> 235
    line [149, 154, 156, 162, 167, 173, 174, 175, 179, 181, 185, 187, 189, 194, 197, 203, 205, 206, 207, 211, 215, 221, 223, 228, 228]
```

2026-11-10 149 → 2026-12-09 228（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `4a662750f0bf` · [字段定义](../../DATASET.md)*
