# Enderfga/claw-orchestrator

⭐ 644 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Enderfga/claw-orchestrator) · [官网](https://github.com/Enderfga/claw-orchestrator#readme) · 个人维护

**多编码 agent CLI 的统一运行时：跨引擎编排与独立校验**

将 Claude Code、Codex、Antigravity、Grok Build、Cursor、OpenCode 及任意 ACP/A2A agent 作为持久会话纳入一个 API 之后运行；同一任务内可跨引擎委托、一模型规划另一引擎执行、用量限额时切换引擎续跑。任务完成以运行时自执行的验收合同（命令、HTTP 探针、截图、diff 策略等）判定为 verified/refuted/unverified，agent 无法改写校验。提供 CLI、仪表盘、MCP server、ACP agent、A2A、OpenAI 兼容端点与 TypeScript SDK，记录每轮模型、tokens、成本与 CLI 版本，支持预算上限与崩溃后恢复。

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

- 跨引擎 fan-out、councils、委托与 session handoff
- 运行时执行的验收合同，运行结束时给出 verified/refuted/unverified
- 每轮账本记录模型、tokens、成本与 CLI 版本，强制 maxBudgetUsd 预算上限
- 以 CLI、MCP server、ACP agent、A2A agent、OpenAI 兼容端点和 TypeScript SDK 提供

## 适用场景

- 在同一任务中让不同厂商的编码 agent 协作分工
- 一个引擎达到用量限额后把会话交接到另一引擎继续
- 要求完成判定由 agent 之外运行的检查来确认的任务
- 为编辑器/客户端以 MCP 或 ACP 方式接入多个引擎

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L18: **Claw Orchestrator** runs Claude Code, Codex, Antigravity, Grok Build, Cursor, OpenCode, any
> L68: - 🔌 **Fits your tools**: a CLI, an MCP server, an ACP agent for editors, an A2A agent, an OpenAI-compatible endpoin

## 星数曲线

```mermaid
xychart-beta
    title "Enderfga/claw-orchestrator 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 599 --> 648
    line [603, 604, 603, 606, 607, 611, 614, 616, 617, 618, 622, 624, 625, 626, 635, 639, 641, 642, 644, 644]
```

2026-11-08 603 → 2026-12-08 644（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `df836bd35707` · [字段定义](../../DATASET.md)*
