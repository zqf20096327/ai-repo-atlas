# wangmiaozero/pi-harness

⭐ 370 · TypeScript · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/wangmiaozero/pi-harness) · [官网](https://wangmiaozero.github.io/pi-harness-website/) · 个人维护 · 中文 README

**给 Pi Coding Agent 的桌面运维工作台：观测、治理与多 Agent 编排**

基于 Electron 的桌面应用，在 Pi Coding Agent 之上提供运维层：Pi 仍负责 agent 运行时与会话，Pi-Harness 增加 Runs/Trace/Replay/Evaluation 的运行记录与对比、Policy/Budget/Checkpoints/Recovery 的权限与恢复机制，以及 Agent Teams、Task DAG 和 Worktree 隔离的多 Agent 编排。还提供通用对话历史浏览（Claude Code、Codex、Cursor、Gemini CLI 等）、本地项目架构图与文件/Git 工作区。安装包内置 Pi 与 Node.js，覆盖 macOS/Windows/Linux。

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

- Runs、Trace、Replay、Run Compare 与 Evaluation 的运行观测与失败调查
- Policy、Budget、Checkpoints、Recovery 提供权限、花费限制与恢复点
- Agent Teams 与 Task DAG 多 Agent 编排，Worktree 隔离各 Agent 改动
- 汇总浏览 Claude Code、Codex、Cursor、Gemini CLI、OpenCode 等对话历史

## 适用场景

- 在图形界面中查看和回放 Pi agent 每次运行做了什么
- 为多个 Pi agent 分配带依赖的任务并传递结果
- 运行出错时从检查点恢复、分叉或重试
- 集中检索多个编码 agent 工具的历史会话

## 场景标签

`多智能体` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L26: Pi still runs every agent. Pi-Harness adds the workspace, run history, recovery and agent teams around it,
> L50: - **Stay on native Pi**: Pi runs the agent loop, sessions, context, tools, models and thinking. Pi-Harness manages 

## 星数曲线

```mermaid
xychart-beta
    title "wangmiaozero/pi-harness 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 359 --> 392
    line [361, 363, 365, 368, 371, 372, 374, 375, 377, 379, 380, 381, 382, 383, 384, 385, 387, 388, 389, 390, 370, 370]
```

2026-11-27 361 → 2026-12-26 370（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a1d43e723dd7` · [字段定义](../../DATASET.md)*
