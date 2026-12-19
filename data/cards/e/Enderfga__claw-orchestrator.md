# Enderfga/claw-orchestrator

⭐ 672 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Enderfga/claw-orchestrator) · [官网](https://github.com/Enderfga/claw-orchestrator#readme) · 个人维护

**为开发者统一编排多个编码代理 CLI 的运行时**

Claw Orchestrator 将 Claude Code、Codex、Antigravity、Grok Build、Cursor、OpenCode 及任意 ACP/A2A 代理作为持久会话收拢到单一 API 之下，支持跨引擎委派、计划/执行分离、用量限额时切换引擎、多代理 swarm 与论坛消息。完成判定由运行时执行的验收契约（命令、HTTP 探针、diff 策略）给出，代理自身不可改写；每轮记录模型、token、成本与 CLI 版本，支持 maxBudgetUsd 预算上限。提供 CLI、MCP server、ACP agent、A2A agent、OpenAI 兼容端点与 TypeScript SDK。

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

- 跨引擎 fan-out、delegation 与 session handoff（用量限额时延续会话）
- 运行时执行的验收契约，判定 verified/refuted/unverified
- 跨引擎每轮账本与 maxBudgetUsd 预算强制
- 提供 CLI、MCP、ACP、A2A、OpenAI 兼容端点与 TypeScript SDK 六种接入方式

## 适用场景

- 在多个编码代理 CLI 之间统一调度任务并跨引擎委派
- 对代理产出的改动执行不可篡改的验收检查
- 跨引擎追踪每轮模型、token 与成本并设置预算上限
- 在编辑器（Zed/JetBrains/Neovim 等）中通过 ACP 切换引擎

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: **Claw Orchestrator** runs Claude Code, Codex, Antigravity, Grok Build, Cursor, OpenCode, any
> L75: - 🔌 **Fits your tools**: a CLI, an MCP server, an ACP agent for editors, an A2A agent, an OpenAI-compatible endpoin
> L85: Requires Node 22+ and at least one engine CLI installed and logged in (`claude`, `codex`, `agy`, `grok` or `opencod

## 星数曲线

```mermaid
xychart-beta
    title "Enderfga/claw-orchestrator 星数(近 21 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 611 --> 677
    line [616, 617, 618, 622, 624, 625, 626, 635, 639, 641, 642, 644, 646, 653, 656, 658, 661, 663, 665, 669, 672]
```

2026-11-20 616 → 2026-12-19 672（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5350af64da4d` · [字段定义](../../DATASET.md)*
