# wangmiaozero/pi-harness

⭐ 385 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/wangmiaozero/pi-harness) · [官网](https://wangmiaozero.github.io/pi-harness-website/) · 个人维护 · 中文 README

**为 Pi Coding Agent 提供桌面工作台：可观测、治理与多 Agent 编排**

围绕 Pi Coding Agent 的桌面应用（Electron），Pi 负责执行 agent 循环、会话、工具与模型，Pi-Harness 在其上提供可视化工作区：运行记录、Trace、Replay、评估与回归基线；通过 Policy、Budget、Checkpoints、Recovery 管理工具权限与花费并支持恢复/分叉/重试；以 Agent Teams 与 Task DAG 协调多个 Pi agent 并用 Worktree 隔离改动。另提供跨工具会话历史浏览（Claude Code、Codex、Cursor、Gemini CLI 等）、项目架构图与 Git 工具。安装器捆绑 Pi 与 Node.js，支持 macOS/Windows/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Runs/Trace/Replay/Run Compare 记录并对比每次 agent 运行
- Policy、Budget、Checkpoints 与 Recovery 支持恢复、分叉或重试
- Agent Teams 与 Task DAG 依赖调度、结果传递与 Worktree 隔离
- 统一浏览 Claude Code、Codex、Cursor、Gemini CLI 等会话历史

## 适用场景

- 在真实项目上查看每次 Pi agent 运行做了什么、失败时回溯
- 把大任务拆给多个 Pi agent，管理依赖与评审门槛
- 为 agent 运行设置工具权限与花费预算
- 汇总多个编码工具的会话历史统一检索

## 场景标签

`多智能体` `编码 Agent` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Observe, control, and orchestrate native Pi agents in one desktop workspace.**
> L24: Pi Coding Agent works well in a terminal. On real projects you soon want more: to see what each run actually did, t
> L30: - **Stay on native Pi**: Pi runs the agent loop, sessions, context, tools, models and thinking. Pi-Harness manages 

## 星数曲线

```mermaid
xychart-beta
    title "wangmiaozero/pi-harness 星数(近 21 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 334 --> 402
    line [397, 381, 339, 341, 359, 360, 361, 363, 365, 368, 371, 372, 374, 375, 377, 379, 380, 381, 382, 383, 384]
```

2026-11-20 397 → 2026-12-19 384（-13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `16cf273e4864` · [字段定义](../../DATASET.md)*
