# wangmiaozero/pi-harness

⭐ 372 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/wangmiaozero/pi-harness) · [官网](https://wangmiaozero.github.io/pi-harness-website/) · 个人维护 · 中文 README

**Pi Coding Agent 的桌面运维工作台：观测、治理与多 Agent 编排**

面向在真实项目中使用 Pi Coding Agent 的开发者的桌面工作台，完整沿用 Pi 的执行引擎（agent loop、会话、模型、工具），在其上提供可视化能力：运行记录/Trace/Replay 与对比、评估与回归基线、工具策略与预算控制、检查点与故障恢复，以及基于任务依赖图的多 Agent 团队编排和 Worktree 隔离。还聚合 Claude Code、Codex、Cursor、Gemini CLI 等工具的会话历史，提供项目架构图与文件/Git 浏览。以 macOS/Windows/Linux 安装包分发，安装包内置 Pi 与 Node.js。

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

- 运行级可观测：Runs、Trace、Replay、Run Compare 与评估/回归基线
- 治理与恢复：工具策略、每运行预算、检查点、恢复/分叉/重试
- 多 Agent 编排：Task DAG、Handoff、Review Gates 与 Worktree 隔离
- 聚合 Claude Code/Codex/Cursor/Gemini CLI 等会话历史统一浏览

## 适用场景

- 在真实项目上使用 Pi 时查看每次运行做了什么、排查失败
- 为大任务拆分给多个 Pi agent 并按依赖调度
- 设置工具权限与预算上限，出错后从检查点恢复
- 统一搜索和续接来自多个编码助手的会话历史

## 场景标签

`编码 Agent` `多智能体` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L6: Pi still runs every agent. Pi-Harness adds the workspace, run history, recovery and agent teams around it,
> L30: - **Stay on native Pi**: Pi runs the agent loop, sessions, context, tools, models and thinking. Pi-Harness manages 
> L89: Pi owns execution and native sessions. Harness observes each run and applies policies, budgets, checkpoints, recove

## 星数曲线

```mermaid
xychart-beta
    title "wangmiaozero/pi-harness 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 368 --> 392
    line [371, 372, 374, 375, 377, 379, 380, 381, 382, 383, 384, 385, 387, 388, 389, 390, 370, 371, 372, 372]
```

2026-12-04 371 → 2027-01-02 372（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 low · 依据 README sha `c68af3414c3b` · [字段定义](../../DATASET.md)*
