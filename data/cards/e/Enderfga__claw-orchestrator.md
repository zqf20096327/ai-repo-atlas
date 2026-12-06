# Enderfga/claw-orchestrator

⭐ 642 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Enderfga/claw-orchestrator) · [官网](https://github.com/Enderfga/claw-orchestrator#readme) · 个人维护

**多编码代理引擎的统一运行时：跨引擎编排、验证与接管**

以 npm 包形式提供的无头运行时，将 Claude Code、Codex、Antigravity、Grok Build、Cursor、OpenCode、任意 ACP/A2A 代理作为持久会话统一到一套 API 与 CLI 标志之后。支持跨引擎委派、一模型规划另一引擎执行、用量限额时自动切换引擎的会话接管、多引擎群聊 swarm、每轮模型/token/成本账本与 maxBudgetUsd 支出上限。运行结果须由运行时执行、代理无法编辑的验收检查（命令/HTTP 探针/diff 策略等）通过才计为 verified。需 Node 22+ 且至少安装并登录一个引擎 CLI。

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

- 一套 API/CLI 统一 Claude Code、Codex、Antigravity、Grok Build、Cursor、OpenCode 等引擎
- 跨引擎 delegation、executor（一模型规划另一引擎执行）与 fallbackEngines 会话接管
- 由运行时执行的验收检查，结果分 verified/refuted/unverified，代理不可编辑
- 提供 CLI、MCP server、ACP agent、A2A agent、OpenAI 兼容端点与 TypeScript SDK

## 适用场景

- 让不同厂商的编码代理在同一任务中协作与互相委派
- 一个引擎到达用量限额时把会话迁移到另一引擎继续
- 无人值守长时间运行代理并强制通过独立验收检查
- 用统一账本追踪多引擎各轮的模型、token 与成本

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A Unified Runtime for Coding Agent CLIs
> L72: subagents and Codex's parallel attempts stay within one vendor. Claw Orchestrator is a headless runtime underneath:
> L175: |**Multi-engine runtime**|One interface and one set of CLI flags over the engines above, any ACP agent, and custom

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5e27b115f4ee` · [字段定义](../../DATASET.md)*
