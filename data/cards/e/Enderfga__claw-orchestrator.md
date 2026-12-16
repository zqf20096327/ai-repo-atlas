# Enderfga/claw-orchestrator

⭐ 665 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Enderfga/claw-orchestrator) · [官网](https://github.com/Enderfga/claw-orchestrator#readme) · 个人维护

**给开发者的多编码 Agent 统一编排运行时**

以单一运行时统一管理 Claude Code、Codex、Antigravity、Grok Build、Cursor、OpenCode 及任意 ACP/A2A agent 的持久会话，提供跨引擎委派、执行器分工、用量超限后切换引擎、多引擎 fan-out 与群体协作（swarm）。完成判定由运行时执行的验收契约（命令、探针、diff 策略）给出，agent 不可改写；每轮记录模型、tokens、成本与 CLI 版本，并支持 maxBudgetUsd 预算上限。需 Node 22+ 且至少安装登录一个引擎 CLI。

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

- 一个 API 统一接入多种编码 agent CLI，支持跨引擎委派与会话接续
- 运行时执行的验收契约判定 run 为 verified/refuted/unverified
- 跨引擎的每轮成本账本与 maxBudgetUsd 预算强制
- 以 CLI、MCP server、ACP agent、A2A agent、OpenAI 兼容端点、TypeScript SDK、OpenClaw 插件多种方式运行

## 适用场景

- 在多厂商编码 agent 之间自动接力以绕过用量上限
- 让一个模型规划、另一个引擎执行编码任务
- 对 agent 产出的代码改动做不可由 agent 自己改写的验收检查
- 在终端、编辑器或自有服务中嵌入统一的 agent 会话能力

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A Unified Runtime for Coding Agent CLIs
> L18: **Claw Orchestrator** runs Claude Code, Codex, Antigravity, Grok Build, Cursor, OpenCode, any
> L75: - 🔌 **Fits your tools**: a CLI, an MCP server, an ACP agent for editors, an A2A agent, an OpenAI-compatible endpoin

## 星数曲线

```mermaid
xychart-beta
    title "Enderfga/claw-orchestrator 星数(近 21 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 606 --> 670
    line [611, 614, 616, 617, 618, 622, 624, 625, 626, 635, 639, 641, 642, 644, 646, 653, 656, 658, 661, 663, 665]
```

2026-11-17 611 → 2026-12-16 665（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a6bf7c81a915` · [字段定义](../../DATASET.md)*
