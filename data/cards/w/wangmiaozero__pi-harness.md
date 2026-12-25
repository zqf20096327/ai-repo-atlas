# wangmiaozero/pi-harness

⭐ 370 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/wangmiaozero/pi-harness) · [官网](https://wangmiaozero.github.io/pi-harness-website/) · 个人维护 · 中文 README

**给 Pi Coding Agent 用户的桌面运维工作台：观测、治理与多 Agent 编排**

围绕 Pi Coding Agent 构建的 Electron 桌面应用，Pi 仍执行 agent 循环，本产品在其外层提供工作区：记录每次运行的 Trace/Replay/Run Compare，设置工具策略、预算、检查点并支持恢复、fork、重试；以团队、任务 DAG 与 worktree 隔离方式在多个 Pi agent 间编排依赖任务；另提供文件/Git 工作区、跨工具会话历史聚合（Claude Code、Codex、Cursor、Gemini CLI、OpenCode、Pi）、本地项目架构图与 provider/模型/Skill 管理。安装器捆绑 Pi 与 Node.js，无需另装依赖。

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

- Runs、Trace、Replay 与 Run Compare 记录并对比每次 agent 运行
- Policy、Budget、Checkpoints、Recovery 提供工具权限、花费上限与恢复点
- Agent Teams、Task DAG 与 Worktree 隔离实现多 Pi agent 任务编排
- 聚合浏览 Claude Code/Codex/Cursor/Gemini CLI/OpenCode/Pi 会话历史

## 适用场景

- 在真实项目上使用 Pi 时查看每次运行实际做了什么并排查失败
- 给 agent 设置预算与工具策略，出错后从检查点恢复或 fork 重试
- 把一个大任务拆给多个 Pi agent 并传递结果
- 集中检索多个 AI 编码工具留下的会话历史

## 场景标签

`多智能体` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### The Operational Superset of Pi Coding Agent
> L24: Pi Coding Agent works well in a terminal. On real projects you soon want more: to see what each run actually did, t
> L87: Pi owns execution and native sessions. Harness observes each run and applies policies, budgets, checkpoints, recove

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `24da5e4d65cb` · [字段定义](../../DATASET.md)*
