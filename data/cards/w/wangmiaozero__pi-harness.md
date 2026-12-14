# wangmiaozero/pi-harness

⭐ 380 · TypeScript · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/wangmiaozero/pi-harness) · [官网](https://wangmiaozero.github.io/pi-harness-website/) · 个人维护 · 中文 README

**Pi Coding Agent 的桌面运维工作台：可观测、治理与多 Agent 编排**

围绕 Pi Coding Agent 构建的 Electron 桌面应用，Pi 本体仍负责 Agent 执行循环、会话、上下文、工具与模型，Pi-Harness 在其上提供 Runs/Trace/Replay 运行观测、工具策略与预算控制、检查点与恢复、评估与回归基线，以及基于任务依赖图和多 Worktree 隔离的多 Agent 团队编排。另含通用会话历史浏览（聚合多种编码 Agent 的历史）、项目架构图与 Git/文件编辑。安装包自带 Pi 与 Node.js，覆盖 macOS/Windows/Linux，macOS 为 ad-hoc 签名、Windows 安装包未签名。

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

- Runs、Trace、Replay 与 Run Compare 的运行记录与失败取证
- 工具策略、每轮预算、检查点与恢复点管理
- 带任务依赖、结果传递、评审门与 Worktree 隔离的多 Agent 编排
- 聚合 Claude Code/Codex/Cursor/Gemini CLI 等会话历史的浏览

## 适用场景

- 在真实项目上查看每次 Pi 运行实际做了什么并从记录中排查失败
- 出错时从检查点恢复、分叉或重试 Agent 工作
- 把大任务拆给多个 Pi Agent 并管理依赖与变更隔离
- 在一个窗口集中管理多个编码 Agent 的对话历史

## 场景标签

`多智能体` `编码 Agent` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L6: Pi still runs every agent. Pi-Harness adds the workspace, run history, recovery and agent teams around it,
> L29: - **Stay on native Pi**: Pi runs the agent loop, sessions, context, tools, models and thinking. Pi-Harness manages 

## 星数曲线

```mermaid
xychart-beta
    title "wangmiaozero/pi-harness 星数(近 22 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 334 --> 402
    line [385, 390, 392, 394, 397, 381, 339, 341, 359, 360, 361, 363, 365, 368, 371, 372, 374, 375, 377, 379, 380, 380]
```

2026-11-15 385 → 2026-12-14 380（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `37d715cb7fb9` · [字段定义](../../DATASET.md)*
