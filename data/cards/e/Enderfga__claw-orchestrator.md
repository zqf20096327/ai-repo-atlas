# Enderfga/claw-orchestrator

⭐ 642 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Enderfga/claw-orchestrator) · [官网](https://github.com/Enderfga/claw-orchestrator#readme) · 个人维护

**为开发者统一运行多家编码 agent CLI 的编排运行时**

一个把 Claude Code、Codex、Antigravity、Grok Build、Cursor、OpenCode 及任意 ACP/A2A agent 作为持久会话运行在同一运行时之下的工具：跨引擎委派、计划与执行分离、用量限额时回退到下一引擎、写仓库会话排队轮流执行。完成判定由运行时执行 agent 不可编写的验收检查（命令、HTTP 探针、截图、diff 策略），并记录每轮的模型、token 与成本，支持 maxBudgetUsd 预算上限。提供 CLI、仪表盘、MCP server、ACP agent、OpenAI 兼容端点与 TypeScript SDK。需 Node 22+ 且至少装好并登录一个引擎 CLI。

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

- 跨引擎委派、计划/执行分离与用量限额时携带上下文回退
- 由运行时执行、agent 无法改写的验收合同（verified/refuted/unverified 判定）
- 跨引擎每轮账本（模型、token、成本、CLI 版本）与 maxBudgetUsd 预算上限
- 多形态接入：CLI、MCP server、ACP agent、A2A、OpenAI 兼容端点、TypeScript SDK

## 适用场景

- 在多台编码 agent CLI 之间分发和委派同一任务
- 用一个模型规划、另一个引擎执行编码工作
- 给 agent 任务设置预算上限并审计每轮成本
- 用量限额时自动把会话切到备用引擎继续进行

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L18: **Claw Orchestrator** runs Claude Code, Codex, Antigravity, Grok Build, Cursor, OpenCode, any
> L65: - 🔌 **Fits your tools**: a CLI, an MCP server, an ACP agent for editors, an A2A agent, an OpenAI-compatible endpoin
> L75: Requires Node 22+ and at least one engine CLI installed and logged in (`claude`, `codex`, `agy`, `grok` or `opencod

## 星数曲线

```mermaid
xychart-beta
    title "Enderfga/claw-orchestrator 星数(近 19 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 595 --> 646
    line [599, 603, 604, 603, 606, 607, 611, 614, 616, 617, 618, 622, 624, 625, 626, 635, 639, 641, 642]
```

2026-11-06 599 → 2026-12-06 642（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `7fa5e98a83f2` · [字段定义](../../DATASET.md)*
