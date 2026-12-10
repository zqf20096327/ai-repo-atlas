# Enderfga/claw-orchestrator

⭐ 653 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Enderfga/claw-orchestrator) · [官网](https://github.com/Enderfga/claw-orchestrator#readme) · 个人维护

**为开发者统一运行多家编码 Agent CLI 的编排运行时**

以 Node.js 运行时形式将 Claude Code、Codex、Antigravity、Grok Build、Cursor、OpenCode 及任意 ACP/A2A agent 作为持久会话统一到一个 API 之后：支持跨引擎委托、一模型规划另一引擎执行、用量限额时的会话接续、多引擎 fan-out 与 swarm 协作。运行时自身执行验收合同（命令/HTTP 探针/diff 策略），只有 agent 未编写的检查通过才计为完成，并按轮次记录模型、token、成本与 CLI 版本，支持 maxBudgetUsd 预算上限。提供 CLI、MCP server、ACP agent、A2A agent、OpenAI 兼容端点、TypeScript SDK 等接入方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨引擎 fan-out、委托、executor 与 fallback 会话接续
- 由运行时执行的验收合同，产出 verified/refuted/unverified 判定
- 按轮次的成本账本与 maxBudgetUsd 全树预算上限
- CLI/MCP/ACP/A2A/OpenAI 兼容端点/TS SDK 多种运行方式

## 适用场景

- 在多个编码 agent 引擎之间切换与混用而无需改调用方式
- 设置预算上限并审计每次运行的模型、token 与成本
- 以 agent 无法修改的验收检查来确认任务完成
- 让不同引擎的 agent 在同一任务中协作或接力

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A Unified Runtime for Coding Agent CLIs
> L18: **Claw Orchestrator** runs Claude Code, Codex, Antigravity, Grok Build, Cursor, OpenCode, any
> L74: - 🔌 **Fits your tools**: a CLI, an MCP server, an ACP agent for editors, an A2A agent, an OpenAI-compatible endpoin

## 星数曲线

```mermaid
xychart-beta
    title "Enderfga/claw-orchestrator 星数(近 19 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 598 --> 658
    line [603, 606, 607, 611, 614, 616, 617, 618, 622, 624, 625, 626, 635, 639, 641, 642, 644, 646, 653]
```

2026-11-11 603 → 2026-12-10 653（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `d7af9e20b6b0` · [字段定义](../../DATASET.md)*
