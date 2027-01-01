# wangmiaozero/pi-harness

⭐ 372 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/wangmiaozero/pi-harness) · [官网](https://wangmiaozero.github.io/pi-harness-website/) · 个人维护 · 中文 README

**Pi Coding Agent 的桌面运维超集：可视化观测、治理与多 Agent 编排**

基于 Electron 的桌面应用，在 Pi Coding Agent 之上提供工作台层：通过 Runs/Trace/Replay/Evaluation 记录并检查每次 agent 运行；Policy/Budget/Checkpoints/Recovery 设置工具权限、支出限额并支持恢复点后 resume/fork/retry；Agent Teams/Task DAG/Worktrees 实现多 Pi agent 的依赖任务编排与变更隔离；附带通用会话历史浏览（读取 Claude Code/Codex/Cursor/Gemini CLI 等历史）与本地项目架构图。安装器捆绑 Pi 与 Node.js，Agent 循环仍由 Pi 执行。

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

- Runs/Trace/Replay/Evaluation 提供每次运行的记录、比较与失败调查
- Policy/Budget/Checkpoints/Recovery 控制工具权限与支出限额并支持恢复
- Agent Teams/Task DAG/Worktrees 多 agent 任务编排与 worktree 隔离
- 统一浏览 Claude Code/Codex/Cursor/Gemini CLI/Pi 会话历史

## 适用场景

- 在真实项目中查看每次 Pi agent 运行实际做了什么并调查失败
- 为大型任务拆分依赖子任务并交给多个 Pi agent 协作
- 给 agent 设置工具策略与预算上限，出错后从检查点恢复
- 在桌面应用中统一管理多来源 AI 编码会话历史

## 场景标签

`多智能体` `编码 Agent` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L33: **Observe, control, and orchestrate native Pi agents in one desktop workspace.**
> L117: Pi owns execution and native sessions. Harness observes each run and applies policies, budgets, checkpoints, recov
> L157: |Task DAG|—|Yes|

## 星数曲线

```mermaid
xychart-beta
    title "wangmiaozero/pi-harness 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 366 --> 392
    line [368, 371, 372, 374, 375, 377, 379, 380, 381, 382, 383, 384, 385, 387, 388, 389, 390, 370, 371, 372, 372]
```

2026-12-03 368 → 2027-01-01 372（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `35a076b3493c` · [字段定义](../../DATASET.md)*
