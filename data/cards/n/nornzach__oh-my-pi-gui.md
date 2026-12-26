# nornzach/oh-my-pi-gui

⭐ 258 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/nornzach/oh-my-pi-gui) · [官网](https://nornzach.github.io/oh-my-pi-gui/) · 个人维护 · 中文 README

**omp 编码 Agent 的桌面 GUI：并行会话、工具调用可视化与用量统计**

基于 Electron/React 的 omp 编码 Agent 图形界面，提供多标签并行会话（每个标签独立 sidecar 与 Git worktree）、分屏对比、diff/Bash/工具调用的专用渲染器、内置终端与浏览器视图、定时任务、Agent Hub、MCP 服务器管理、模型与 Provider 管理、本地统计仪表盘与语音听写。DMG/NSIS/便携包内置 omp Agent，无需单独安装 omp、Bun 或 Node，与 TUI 共享 ~/.omp 配置与会话。模型请求仍发往用户配置的 Provider，凭据与外部 Git/OpenSSH/MCP 工具需另行配置。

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

- 多标签并行会话，每标签独立 sidecar、会话与消息队列，支持 Git worktree
- 内置 Terminal 与完整 Browser 视图，可观察或接管 Agent 的命令与页面操作
- 从兼容 OpenAI/Anthropic 端点拉取模型列表并管理自定义 Provider
- 本地统计仪表盘：请求、token、成本、缓存与速度

## 适用场景

- 在图形界面同时运行多个编码 Agent 会话并分屏对比
- 审查 Agent 产生的 diff 与工具调用而不丢失对话线程
- 管理多个 Provider 与模型角色分配并跟踪本地用量成本
- 把重复请求变成定时任务并查看运行洞察

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A desktop home for parallel coding agents.**
> L21: Built on omp, this Electron desktop app bundles its own agent: **users of the DMG, NSIS, and portable packages do n
> L48: |**Providers**|Sign in, add/edit/remove custom providers, and fetch a model list from compatible OpenAI or Anthropi

## 星数曲线

```mermaid
xychart-beta
    title "nornzach/oh-my-pi-gui 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 191 --> 265
    line [197, 203, 205, 206, 207, 211, 215, 221, 223, 228, 235, 237, 240, 239, 241, 243, 249, 251, 253, 255, 257, 259, 258, 258]
```

2026-11-27 197 → 2026-12-26 258（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d9031d32ae39` · [字段定义](../../DATASET.md)*
