# Enderfga/claw-orchestrator

⭐ 624 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/Enderfga/claw-orchestrator) · [官网](https://github.com/Enderfga/claw-orchestrator#readme) · 个人维护

**统一运行时调度多个编码 agent CLI 并由运行时验证结果**

面向开发者的编码 agent 编排运行时：将 Claude Code、Codex、Antigravity、Grok Build、Cursor、OpenCode 及任意 ACP agent 作为持久会话收拢在一套 API 之后，支持 fan-out 多引擎并行、council 共识、会话跨引擎交接、目标模式长任务与花费上限。核心机制是由运行时（而非 agent 自己）执行验收合同中的检查命令并读取退出码，判定 verified/refuted/unverified；每次运行有检查点可恢复崩溃，并逐轮记录模型、token 与成本。需要 Node 22+ 且至少安装并登录一个引擎 CLI。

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

- 运行时自行执行验收合同（命令/HTTP 探针/截图/diff 策略/文件断言），agent 无法代写判定
- 一个 API 接入多个厂商引擎，支持 fan-out、council 与 session handoff
- 检查点化工作流可从崩溃中恢复；跨引擎统一成本账本与 maxBudgetUsd 上限
- 提供 CLI、MCP server、ACP agent、OpenAI 兼容端点与 TypeScript SDK 多种接入方式

## 适用场景

- 让多个编码 agent 并行解决同一任务并综合结果
- 要求任务完成以独立检查通过为准的自动化修复流程
- 跨多个 agent 引擎统计模型成本与 verified 率
- 在编辑器或 MCP 客户端中切换使用不同引擎的 agent

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Claw Orchestrator** runs Claude Code, Codex, Antigravity, Grok Build, Cursor, OpenCode and any
> L17: Agent Client Protocol agent (Kimi Code, dsh) as persistent sessions behind one API.
> L59: - 🔌 **Fits your tools**: a CLI, an MCP server, an ACP agent for editors, an OpenAI-compatible endpoint, a TypeScrip

## 星数曲线

```mermaid
xychart-beta
    title "Enderfga/claw-orchestrator 星数(近 18 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 597 --> 626
    line [600, 601, 602, 604, 599, 603, 604, 603, 606, 607, 611, 614, 616, 617, 618, 622, 624, 624]
```

2026-10-27 600 → 2026-11-29 624（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ae5d2e76f969` · [字段定义](../../DATASET.md)*
