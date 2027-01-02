# Enderfga/claw-orchestrator

⭐ 682 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Enderfga/claw-orchestrator) · [官网](https://github.com/Enderfga/claw-orchestrator#readme) · 个人维护

**统一运行时调度多家编码 Agent CLI 并以独立校验判定完成**

以单一运行时统一管理 Claude Code、Codex、Antigravity、Grok Build、Cursor、OpenCode 等 CLI 与 ACP/A2A agent，将其作为持久会话挂在一个 API 后。提供跨引擎委派、计划与执行分离、用量限额自动切换引擎、群协作、每轮成本与模型台账，以及由运行时执行的验收契约——完成判定为 verified/refuted/unverified。要求 Node 22+ 且至少安装并登录一个引擎 CLI，通过 npm 全局安装。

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

- 跨引擎 fan-out、群协作与会话在不同引擎间交接
- 运行时执行 agent 不可编辑的验收契约与 holdout 检查
- 每轮记录模型、token、成本与 CLI 版本，支持 maxBudgetUsd 预算上限
- 提供 CLI、MCP server、ACP agent、A2A agent、OpenAI 兼容端点与 TypeScript SDK

## 适用场景

- 让一个模型规划、另一个引擎执行编码任务
- 会话撞到用量上限时自动切到下一个引擎继续
- 要求代码修改必须通过 agent 未编写的检查才算完成
- 在编辑器（Zed/JetBrains/Neovim 等）中通过 ACP 使用多引擎编码 agent

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: **Claw Orchestrator** runs Claude Code, Codex, Antigravity, Grok Build, Cursor, OpenCode, any
> L21: as persistent sessions behind one API. Agents on different engines work together inside one task: an agent hands
> L78: - 🔌 **Fits your tools**: a CLI, an MCP server, an ACP agent for editors, an A2A agent, an OpenAI-compatible endpoin

## 星数曲线

```mermaid
xychart-beta
    title "Enderfga/claw-orchestrator 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 631 --> 686
    line [635, 639, 641, 642, 644, 646, 653, 656, 658, 661, 663, 665, 669, 672, 673, 674, 675, 676, 679, 681, 682, 682]
```

2026-12-03 635 → 2027-01-02 682（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `bc150e49fe06` · [字段定义](../../DATASET.md)*
