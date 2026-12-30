# 777genius/agent-teams-ai

⭐ 2,766 · TypeScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/777genius/agent-teams-ai) · [官网](https://agentteams.live) · 组织维护

**把 AI agent 组织成团队协作的桌面编排工作台**

Electron 桌面应用（macOS/Windows/Linux），用于创建并运行 AI agent 团队：每个团队最多 30 个成员，可指定 lead、角色、模型与运行时；支持跨团队消息传递与任务交接、Kanban 看板、执行日志、token 用量与预算分析、定时调度（含 cron）与逐项工具审批。运行时自动检测本机已装的 Claude Code、Codex、OpenCode，也可在 UI 内连接其他编码服务；无自建云后端，数据由本地应用管理。安装包从 GitHub Releases 下载，无额外前置依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单团队最多 30 个 agent，支持角色分配、模型/运行时逐员选择与跨团队协调
- 自动检测 Claude Code、Codex、OpenCode 运行时，并可连接 Cursor、GitHub Copilot、Kimi 等服务
- token 用量、成本估算与按团队/项目/全局的预算告警
- 本地优先：团队、任务与项目数据由桌面应用本地管理

## 适用场景

- 把编码任务拆给多个 agent 团队并由 lead 汇总结果
- 用 Kanban 与执行日志跟踪各 agent 的任务进展
- 按模型/团队统计 token 消耗并设置预算告警
- 用 cron 定时调度单个 agent 或整个团队执行任务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16:  Free, open-source desktop app for macOS, Windows and Linux. For coding and broader project work. 300+ models · 200
> L133: Agent Teams AI is a free, open-source workspace for building and running AI teams across Codex, Claude Code, OpenC
> L151: - **Multi-provider orchestration** — choose a runtime and model for each teammate. Auto-detect installed Claude Co

## 星数曲线

```mermaid
xychart-beta
    title "777genius/agent-teams-ai 星数(近 25 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2565 --> 2784
    line [2583, 2592, 2598, 2608, 2614, 2615, 2616, 2620, 2624, 2631, 2637, 2644, 2655, 2661, 2664, 2669, 2671, 2675, 2680, 2681, 2686, 2688, 2693, 2711, 2766]
```

2026-12-01 2,583 → 2026-12-30 2,766（+183）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `9b2798d3a323` · [字段定义](../../DATASET.md)*
