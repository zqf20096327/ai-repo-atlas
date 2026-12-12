# Enderfga/claw-orchestrator

⭐ 656 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Enderfga/claw-orchestrator) · [官网](https://github.com/Enderfga/claw-orchestrator#readme) · 个人维护

**为开发者在统一运行时下编排多家编码 Agent CLI**

一个统一运行时，把 Claude Code、Codex、Antigravity、Grok Build、Cursor、OpenCode 及任意 ACP/A2A agent 作为持久会话挂到同一 API 之后：支持跨引擎委派、一个模型规划另一个引擎执行、用量限额时会话接力到下一引擎。运行时强制执行 agent 未能编写的验收检查，通过后才计为完成；每一轮记录模型、tokens、成本与 CLI 版本，并支持 maxBudgetUsd 预算上限。以 npm 包分发，提供 CLI、MCP server、ACP agent、A2A agent、OpenAI 兼容端点与 TypeScript SDK。需要 Node 22+ 和至少一个已登录的引擎 CLI。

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

- 跨引擎 fan-out、委派与会话接力（fallbackEngines）
- 由运行时执行的验收契约，运行结果分 verified/refuted/unverified
- 跨引擎每轮成本台账与预算上限
- 以 CLI/MCP/ACP/A2A/OpenAI 兼容端点/TS SDK 多种方式运行

## 适用场景

- 在同一任务里让不同引擎的 agent 协作分工
- 用量限额或崩溃时把会话迁到其他引擎继续
- 用独立于 agent 的检查判定任务是否真正完成
- 给编辑器或 MCP 宿主统一接入多家编码 agent

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A Unified Runtime for Coding Agent CLIs
> L18: **Claw Orchestrator** runs Claude Code, Codex, Antigravity, Grok Build, Cursor, OpenCode, any

## 星数曲线

```mermaid
xychart-beta
    title "Enderfga/claw-orchestrator 星数(近 19 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 601 --> 661
    line [606, 607, 611, 614, 616, 617, 618, 622, 624, 625, 626, 635, 639, 641, 642, 644, 646, 653, 656]
```

2026-11-13 606 → 2026-12-12 656（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `d20073807493` · [字段定义](../../DATASET.md)*
