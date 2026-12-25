# corrm/beflow

⭐ 11 · TypeScript · MIT · 推送 2026-06-26 · [GitHub](https://github.com/corrm/beflow) · 个人维护

**看板任务驱动 AI 编码代理生成 PR 的编排 CLI**

beflow 是一个 AI 代理编排 CLI：将项目看板（Plane 或 Linear）上的工作项转化为代理生成的 pull request，用户负责决策、审查与合并，代理执行调查、规格化、编码与开 PR，并同步看板状态。关键机制包括：每次变更前的策略门（AGENTOWNERS 风格、最严者优先，支持 block/require_approval/allow）、tracker-blind 设计（代理不感知具体看板，通过适配器接入）、三种运行模式（autonomous/supervised/open）、可恢复的运行记录与隔离 git worktree，以及可选的第二模型 advisor 在运行后审查代理输出并纠正漂移。运行依赖 Bun ≥1.0、支持 ACP 的编码代理 CLI、git 与 gh CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 策略门在变更进入 review 前执行 block/require_approval/allow 判定
- tracker-blind 架构：同一代理跨 Plane 与 Linear 工作
- 三种运行模式（headless 自治/交互监督/原生 TUI），运行可恢复并持久化 worktree
- 可选 advisor：第二模型在运行后审查并重新派发或暂停漂移任务

## 适用场景

- 把项目看板上的 backlog 任务自动派发给编码代理直至产出 PR
- 在保留人工审查与策略门的前提下让代理在真实仓库上自治运行
- 同时接入多个任务看板而不改动代理、提示词与契约配置

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An AI-agent orchestration CLI for governed autonomy — drives your backlog to
> L22: The agent is **tracker-blind**. All tracker I/O happens at the boundaries of a
> L43: - A **coding-agent CLI** that speaks ACP

## 星数曲线

```mermaid
xychart-beta
    title "corrm/beflow 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-10 10 → 2026-12-25 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `6cac5a9997db` · [字段定义](../../DATASET.md)*
