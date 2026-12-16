# nornzach/oh-my-pi-gui

⭐ 243 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/nornzach/oh-my-pi-gui) · [官网](https://nornzach.github.io/oh-my-pi-gui/) · 个人维护 · 中文 README

**omp 编码 Agent 的桌面 GUI：并行会话与可视化管理**

基于 Electron/React 的桌面应用，为 omp 编码 Agent 提供图形界面：多标签并行会话（各自 sidecar 与 Git worktree）、分屏对比、工具调用可视化渲染（diff/Bash/grep）、模型与 provider 管理、本地用量统计与成本追踪、MCP 服务器管理、定时任务、语音听写与 relay 协作。DMG/NSIS/便携包内置 agent 运行时，无需单独安装 omp/Bun/Node；与 TUI 共享 ~/.omp 配置与会话。支持英文、中文、俄文界面。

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

- 并行会话：多标签独立 sidecar，Git worktree 隔离与分屏对比
- 内置 OMP Core 运行时，安装包用户无需另装 omp/Bun/Node
- provider 管理：可从兼容 OpenAI/Anthropic 端点拉取模型列表并编辑
- 本地统计面板：请求、token、成本、缓存与速度指标

## 适用场景

- 同时在多个项目中并行运行编码 Agent 会话
- 图形化管理模型 provider、角色分配与用量开销
- 审查 Agent 的 diff 与工具调用并排队后续指令
- 把重复请求设为定时任务并查看运行洞察

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: Keep the conversation, code changes, and agent activity in one place. Review a diff while another session works in 
> L21: Built on omp, this Electron desktop app bundles its own agent: **users of the DMG, NSIS, and portable packages do n

## 星数曲线

```mermaid
xychart-beta
    title "nornzach/oh-my-pi-gui 星数(近 24 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 168 --> 247
    line [174, 175, 179, 181, 185, 187, 189, 194, 197, 203, 205, 206, 207, 211, 215, 221, 223, 228, 235, 237, 240, 239, 241, 241]
```

2026-11-17 174 → 2026-12-16 241（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `90525cd69d43` · [字段定义](../../DATASET.md)*
