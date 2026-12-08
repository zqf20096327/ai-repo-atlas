# nornzach/oh-my-pi-gui

⭐ 228 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/nornzach/oh-my-pi-gui) · [官网](https://nornzach.github.io/oh-my-pi-gui/) · 个人维护 · 中文 README

**omp 编码代理的桌面 GUI：并行会话与用量可视化管理**

基于 Electron/React 的桌面应用，为 omp 编码代理提供图形界面：多标签并行会话、分屏对比、diff 与工具调用渲染、模型/提供商管理、本地用量统计与计划任务。安装包内置 omp 运行时，DMG/NSIS/便携包用户无需另装 omp、Bun 或 Node；共享 `~/.omp` 配置与会话数据，与 TUI 互补。支持中英俄三语界面，提供 macOS/Windows/Linux 安装包。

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

- 多标签并行会话，每个会话独立 sidecar 与 Git worktree
- 模型/提供商管理，兼容 OpenAI/Anthropic 端点拉取模型列表
- 内置 Terminal 与完整 Browser 视图，代理工具可被用户观察或接管
- 本地统计仪表盘：请求数、token、成本、缓存与速度

## 适用场景

- 同时运行多个编码代理会话并分屏审阅 diff
- 在图形界面中配置多个提供商、模型与角色分配
- 查看代理会话的本地成本与 token 用量统计
- 把重复请求设置为定时任务并查看运行报告

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: Built on omp, this Electron desktop app bundles its own agent: **users of the DMG, NSIS, and portable packages do n
> L3: **A desktop home for parallel coding agents.**

## 星数曲线

```mermaid
xychart-beta
    title "nornzach/oh-my-pi-gui 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 132 --> 236
    line [140, 149, 154, 156, 162, 167, 173, 174, 175, 179, 181, 185, 187, 189, 194, 197, 203, 205, 206, 207, 211, 215, 221, 223, 228, 228]
```

2026-11-08 140 → 2026-12-08 228（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b869a5e535bc` · [字段定义](../../DATASET.md)*
