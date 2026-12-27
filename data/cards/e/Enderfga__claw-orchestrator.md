# Enderfga/claw-orchestrator

⭐ 679 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Enderfga/claw-orchestrator) · [官网](https://github.com/Enderfga/claw-orchestrator#readme) · 个人维护

**给开发者用一个运行时统一调度多家编码 Agent CLI**

一个把 Claude Code、Codex、Antigravity、Grok Build、Cursor、OpenCode 及任意 ACP/A2A agent 作为持久会话挂在同一 API 之后的运行时。核心机制包括跨引擎委派与回退、多引擎 swarm 协作、由运行时执行的验收契约（运行 agent 未编写的检查后判定 verified/refuted/unverified）、逐轮计费台账与 maxBudgetUsd 支出上限、工作流检查点恢复。以 npm 全局包分发，要求 Node 22+ 与至少一个已登录的引擎 CLI。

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

- 跨引擎 fan-out、委派、会话交接与用量限额回退
- 运行时执行验收契约，运行结果判定为 verified/refuted/unverified
- 逐轮记录模型、tokens、成本与 CLI 版本，强制 maxBudgetUsd 上限
- 提供 CLI、MCP server、ACP agent、A2A agent、OpenAI 兼容端点与 TypeScript SDK 多种接入方式

## 适用场景

- 让不同厂商的编码 agent 在同一个任务里协作分工
- 在某个引擎达到用量上限时把会话切到另一引擎继续
- 为自动化编码任务设置预算上限与不可篡改的验收检查
- 在编辑器（Zed/JetBrains/Neovim 等）里通过 ACP 接入统一运行时

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L19: **Claw Orchestrator** runs Claude Code, Codex, Antigravity, Grok Build, Cursor, OpenCode, any
> L82: subagents and Codex's parallel attempts stay within one vendor. Claw Orchestrator is a headless runtime underneath:
> L88: Requires Node 22+ and at least one engine CLI installed and logged in (`claude`, `codex`, `agy`, `grok` or `opencod

## 星数曲线

```mermaid
xychart-beta
    title "Enderfga/claw-orchestrator 星数(近 23 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 619 --> 684
    line [624, 625, 626, 635, 639, 641, 642, 644, 646, 653, 656, 658, 661, 663, 665, 669, 672, 673, 674, 675, 676, 679, 679]
```

2026-11-28 624 → 2026-12-27 679（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8fb258d29938` · [字段定义](../../DATASET.md)*
