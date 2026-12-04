# Enderfga/claw-orchestrator

⭐ 639 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Enderfga/claw-orchestrator) · [官网](https://github.com/Enderfga/claw-orchestrator#readme) · 个人维护

**统一运行时编排 Claude Code/Codex 等多个编码 agent CLI**

以单个运行时和 API 管理多个编码 agent CLI（Claude Code、Codex、Antigravity、Grok Build、Cursor、OpenCode、任意 ACP/A2A agent）的持久会话：支持跨引擎委托、一个模型规划另一引擎执行、用量受限时会话迁移、运行时执行的验收契约（结果判 verified/refuted/unverified）、每轮记录模型/令牌/成本、maxBudgetUsd 预算上限。提供 CLI、MCP server、ACP agent、A2A agent、OpenAI 兼容端点、TypeScript SDK 等接入方式。需 Node 22+ 且至少安装并登录一个引擎 CLI。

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

- 跨引擎委托与会话迁移（delegation/fallbackEngines/session_handoff）
- 由运行时执行验收契约，agent 无法编辑检查项
- 每轮账本记录模型、令牌、成本与引擎 CLI 版本，支持 maxBudgetUsd 上限
- 同一运行时以 CLI/MCP/ACP/A2A/OpenAI 兼容端点/TS SDK 多种方式接入

## 适用场景

- 在多个编码 agent CLI 之上做统一任务编排与故障切换
- 要求 agent 的产出通过其未参与编写的检查才算完成
- 追踪多引擎会话的成本与来源
- 为编辑器或 MCP 宿主提供统一的 agent 接入点

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L1: Claw Orchestrator: one runtime over Claude Code, Codex, Antigravity, Grok Build, Cursor, OpenCode, ACP and A2A agent
> L5:  A Unified Runtime for Coding Agent CLIs
> L65: subagents and Codex's parallel attempts stay within one vendor. Claw Orchestrator is a headless runtime underneath:

## 星数曲线

```mermaid
xychart-beta
    title "Enderfga/claw-orchestrator 星数(近 19 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 595 --> 643
    line [602, 604, 599, 603, 604, 603, 606, 607, 611, 614, 616, 617, 618, 622, 624, 625, 626, 635, 639]
```

2026-11-01 602 → 2026-12-04 639（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e9c4d56079af` · [字段定义](../../DATASET.md)*
