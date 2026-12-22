# Enderfga/claw-orchestrator

⭐ 673 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Enderfga/claw-orchestrator) · [官网](https://github.com/Enderfga/claw-orchestrator#readme) · 个人维护

**统一运行时调度 Claude Code、Codex 等编码代理 CLI**

以 Node 服务形式将多个编码代理 CLI（Claude Code、Codex、Antigravity、Grok Build、Cursor、OpenCode、ACP/A2A 代理）作为持久会话收拢到一套 API 之后：支持跨引擎委派、多引擎 fan-out、会话在用量上限时切换引擎、每轮记录模型/令牌/成本账本，以及由运行时执行、代理无法改写的验收契约检查。通过 npm 安装，提供 CLI、仪表盘、MCP server、ACP agent、OpenAI 兼容端点与 TypeScript SDK 等接入方式。要求 Node 22+ 且至少装好并登录一个引擎 CLI。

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

- 多引擎统一为一套 CLI 旗标与会话 API，支持跨引擎委派与接力
- 验收契约由运行时执行，运行结果标记 verified/refuted/unverified
- 每轮账本记录模型、令牌、成本与引擎 CLI 版本，并有 maxBudgetUsd 开销上限
- 以 MCP server、ACP agent、A2A agent、OpenAI 兼容端点与 TypeScript SDK 多方式接入

## 适用场景

- 让不同厂商的编码代理在同一任务里协作分工
- 一个模型规划、另一个引擎执行的长时自动化开发流程
- 为代理运行的改动设置其自身无法改写的验收检查
- 在某个引擎达到用量上限时自动切换到下一引擎继续会话

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A Unified Runtime for Coding Agent CLIs
> L18: **Claw Orchestrator** runs Claude Code, Codex, Antigravity, Grok Build, Cursor, OpenCode, any
> L22: engine when one hits its usage limit. Everything runs headless, from one command to the end. A run counts as done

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0bc3c69f234a` · [字段定义](../../DATASET.md)*
