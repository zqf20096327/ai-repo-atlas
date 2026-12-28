# Enderfga/claw-orchestrator

⭐ 679 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Enderfga/claw-orchestrator) · [官网](https://github.com/Enderfga/claw-orchestrator#readme) · 个人维护 · 中文 README

**给开发者一个运行时统一调度多家编码 agent CLI**

一个以 npm 发布的编码 agent 编排运行时：把 Claude Code、Codex、Antigravity、Grok Build、Cursor、OpenCode 及任意 ACP/A2A agent 作为持久会话纳入同一 API 之下，支持跨引擎委派、规划/执行分离、用量上限后的会话接力、预算封顶与逐轮成本/模型/token 记账。核心机制是运行时执行的验收契约——任务完成判定依赖 agent 本人未编写的检查，输出 verified/refuted/unverified。提供 CLI、MCP server、ACP agent、A2A agent、OpenAI 兼容端点与 TypeScript SDK 多种接入方式。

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

- 跨引擎 fan-out、council、委派与会话接力，多厂商 agent 在同一任务内协作
- 运行时执行验收契约，判定 verified/refuted/unverified，agent 无法自写检查
- maxBudgetUsd 预算封顶与逐轮 model/tokens/cost/CLI 版本账本
- 崩溃可恢复的工作流检查点、resume/retry 与 goal 无人值守循环

## 适用场景

- 在同一任务里让一个模型规划、另一个引擎执行
- 会话撞到用量上限时自动换引擎续跑
- 给无法自证的任务结果加独立验收检查
- 把编码 agent 以 MCP/ACP/A2A 形式接入编辑器与服务

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A Unified Runtime for Coding Agent CLIs
> L19: **Claw Orchestrator** runs Claude Code, Codex, Antigravity, Grok Build, Cursor, OpenCode, any
> L82: subagents and Codex's parallel attempts stay within one vendor. Claw Orchestrator is a headless runtime underneath:

## 星数曲线

```mermaid
xychart-beta
    title "Enderfga/claw-orchestrator 星数(近 23 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 619 --> 684
    line [624, 625, 626, 635, 639, 641, 642, 644, 646, 653, 656, 658, 661, 663, 665, 669, 672, 673, 674, 675, 676, 679, 679]
```

2026-11-29 624 → 2026-12-28 679（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3e12fc5af20d` · [字段定义](../../DATASET.md)*
