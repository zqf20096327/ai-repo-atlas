# wangmiaozero/pi-harness

⭐ 370 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/wangmiaozero/pi-harness) · [官网](https://wangmiaozero.github.io/pi-harness-website/) · 个人维护 · 中文 README

**Pi Coding Agent 的桌面运维工作台：观测、治理与多 Agent 编排**

围绕 Pi Coding Agent 构建的 Electron 桌面应用：Pi 保留 agent 循环、会话、工具与模型的执行，Pi-Harness 在其上提供 Runs/Trace/Replay/Evaluation 的运行观测，Policy/Budget/Checkpoints/Recovery 的权限与预算控制及故障恢复，以及 Agent Teams、Task DAG、Worktree 隔离的多 Agent 编排。另含统一会话历史（聚合多工具记录）、项目架构图与文件/Git 工作区。提供 macOS/Windows/Linux 安装包，安装器内置 Pi、Node.js，无需预装。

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

- Runs、Trace、Replay 与 Evaluation 记录并可对比每次运行
- Policy、Budget、Checkpoints 与 Recovery 支持恢复、fork 或重试
- Agent Teams 与 Task DAG 编排多个 Pi agent，Worktree 隔离各自改动
- 统一浏览 Claude Code、Codex、Cursor、Gemini CLI 等工具的会话历史

## 适用场景

- 在真实项目中查看每次 agent 运行的工具活动与失败证据
- 为大型任务拆分依赖任务并分派给多个 Pi agent 协作
- 设置工具权限与花费预算，失败时从检查点恢复工作
- 集中搜索与续接来自多个编码工具的会话历史

## 场景标签

`编码 Agent` `多智能体` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L23: ### The Operational Superset of Pi Coding Agent
> L26: Pi still runs every agent. Pi-Harness adds the workspace, run history, recovery and agent teams around it,
> L107: Pi owns execution and native sessions. Harness observes each run and applies policies, budgets, checkpoints, recov

## 星数曲线

```mermaid
xychart-beta
    title "wangmiaozero/pi-harness 星数(近 22 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 357 --> 393
    line [360, 361, 363, 365, 368, 371, 372, 374, 375, 377, 379, 380, 381, 382, 383, 384, 385, 387, 388, 389, 390, 370]
```

2026-11-26 360 → 2026-12-25 370（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `b5b13ae8ce6c` · [字段定义](../../DATASET.md)*
