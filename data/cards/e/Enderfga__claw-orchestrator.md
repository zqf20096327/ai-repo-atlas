# Enderfga/claw-orchestrator

⭐ 665 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Enderfga/claw-orchestrator) · [官网](https://github.com/Enderfga/claw-orchestrator#readme) · 个人维护

**为开发者统一运行多个编码 agent CLI 的编排运行时**

把 Claude Code、Codex、Antigravity、Grok Build、Cursor、OpenCode、ACP/A2A agent 等作为持久会话运行在同一运行时之后，提供统一 API。关键机制包括跨引擎委托与执行者分工、用量上限时的会话接续（fallbackEngines）、由运行时执行且 agent 不可编辑的验收检查、每轮模型/Token/成本台账与预算上限，以及检查点恢复、重试与 goal 无人值守模式。以 npm 包分发，提供 CLI、MCP server、ACP agent、A2A agent、OpenAI 兼容端点、TypeScript SDK 与 OpenClaw 插件多种接入方式；要求 Node 22+ 及至少一个已登录的引擎 CLI。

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

- 多引擎编码 agent 的统一会话运行时（Claude Code/Codex/Antigravity/Grok Build/Cursor/OpenCode/ACP/A2A）
- 运行时执行的验收检查（acceptance contracts），agent 无法自行编写或篡改
- 跨引擎委托、执行者分工与用量上限时的会话接续
- 每轮 model/tokens/cost 台账与 maxBudgetUsd 预算上限，检查点恢复

## 适用场景

- 在多个编码 agent CLI 之间切换或让它们协同完成同一任务
- 一个模型规划、另一个引擎执行代码修改的分工流程
- 需要无人值守长期运行且带独立验收检查的 agent 工作流
- 通过 MCP/ACP/OpenAI 兼容端点把 agent 会话接入编辑器或自有服务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A Unified Runtime for Coding Agent CLIs
> L18: **Claw Orchestrator** runs Claude Code, Codex, Antigravity, Grok Build, Cursor, OpenCode, any
> L75: - 🔌 **Fits your tools**: a CLI, an MCP server, an ACP agent for editors, an A2A agent, an OpenAI-compatible endpoin

## 星数曲线

```mermaid
xychart-beta
    title "Enderfga/claw-orchestrator 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 609 --> 670
    line [614, 616, 617, 618, 622, 624, 625, 626, 635, 639, 641, 642, 644, 646, 653, 656, 658, 661, 663, 665, 665]
```

2026-11-18 614 → 2026-12-17 665（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1a654c005cce` · [字段定义](../../DATASET.md)*
