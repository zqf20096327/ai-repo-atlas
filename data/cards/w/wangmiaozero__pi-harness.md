# wangmiaozero/pi-harness

⭐ 375 · TypeScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/wangmiaozero/pi-harness) · [官网](https://wangmiaozero.github.io/pi-harness-website/) · 个人维护 · 中文 README

**Pi Coding Agent 的桌面运维工作台：观测、治理与多 Agent 编排**

围绕 Pi Coding Agent 构建的 Electron 桌面应用，Pi 继续执行 agent 循环，本产品在其上提供工作区与控制面：Runs/Trace/Replay/Evaluation 记录并对比每次运行，Policy/Budget/Checkpoints/Recovery 控制工具权限与花费并支持恢复、分叉与重试，Agent Teams/Task DAG/Worktrees 编排多 agent 协作。另含多来源会话历史聚合、项目架构图、模型与凭据管理。安装器捆绑 Pi 与 Node.js，社区版 macOS 为 ad-hoc 签名、Windows 未签名。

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

- Runs/Trace/Replay/Run Compare 从录制证据排查失败
- Policy、Budget、Checkpoints、Recovery 的治理与恢复机制
- Agent Teams 与 Task DAG 多 agent 编排，Worktree 隔离改动
- 聚合 Claude Code/Codex/Cursor/Gemini CLI 等会话历史

## 适用场景

- 在真实项目中查看并调查 Pi agent 每次运行做了什么
- 运行出错时从 checkpoint 恢复、分叉或重试
- 把大任务拆给多个 Pi agent 并管理依赖与审查门
- 在一个窗口统一浏览多种 coding agent 的历史会话

## 场景标签

`多智能体` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Observe, control, and orchestrate native Pi agents in one desktop workspace.**
> L29: - **Stay on native Pi**: Pi runs the agent loop, sessions, context, tools, models and thinking. Pi-Harness manages 
> L87: Pi owns execution and native sessions. Harness observes each run and applies policies, budgets, checkpoints, recove

## 星数曲线

```mermaid
xychart-beta
    title "wangmiaozero/pi-harness 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 144 --> 420
    line [167, 363, 375, 377, 376, 381, 385, 390, 392, 394, 397, 381, 339, 341, 359, 360, 361, 363, 365, 368, 371, 372, 374, 375]
```

2026-11-07 167 → 2026-12-07 375（+208）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `83cf45b8719a` · [字段定义](../../DATASET.md)*
