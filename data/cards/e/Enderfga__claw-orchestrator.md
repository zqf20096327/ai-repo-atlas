# Enderfga/claw-orchestrator

⭐ 673 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Enderfga/claw-orchestrator) · [官网](https://github.com/Enderfga/claw-orchestrator#readme) · 个人维护

**一个运行时统一调度多家编码 Agent CLI**

把 Claude Code、Codex、Antigravity、Grok Build、Cursor、OpenCode 及任意 ACP/A2A agent 作为持久会话接入同一 API 之下，支持跨引擎委托、群 swarm、会话在不同引擎间交接与用量超限后接力。任务完成以运行时执行的验收合同（命令、HTTP 探针、diff 策略等，agent 不可编辑）判定为 verified/refuted/unverified；每轮记录模型、token、成本与 CLI 版本，支持预算上限与崩溃后恢复。以 npm 包分发，需 Node 22+ 及至少一个已登录的引擎 CLI。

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

- 跨引擎 fan-out、群协作与会话在引擎间交接（含用量超限 fallback）
- 由运行时执行、agent 不可编辑的验收合同验证（verified/refuted/unverified）
- 每轮记录模型、token、成本与 CLI 版本的账本，maxBudgetUsd 预算上限
- 提供 CLI、MCP server、ACP agent、A2A agent、OpenAI 兼容端点与 TypeScript SDK

## 适用场景

- 让不同厂商的编码 agent 在同一任务中协作分工
- 任务完成必须通过独立验收检查的自动化修码流程
- 一个引擎用量超限时把会话无缝切到另一个引擎
- 在编辑器或 MCP 宿主里按引擎切换调用多家 agent

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A Unified Runtime for Coding Agent CLIs
> L19: **Claw Orchestrator** runs Claude Code, Codex, Antigravity, Grok Build, Cursor, OpenCode, any
> L82: subagents and Codex's parallel attempts stay within one vendor. Claw Orchestrator is a headless runtime underneath:

## 星数曲线

```mermaid
xychart-beta
    title "Enderfga/claw-orchestrator 星数(近 21 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 613 --> 678
    line [618, 622, 624, 625, 626, 635, 639, 641, 642, 644, 646, 653, 656, 658, 661, 663, 665, 669, 672, 673, 673]
```

2026-11-23 618 → 2026-12-22 673（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `06919771508d` · [字段定义](../../DATASET.md)*
