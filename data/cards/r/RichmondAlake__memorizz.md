# RichmondAlake/memorizz

⭐ 803 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/RichmondAlake/memorizz) · [官网](https://github.com/RichmondAlake/memorizz) · 个人维护

**为 AI agent 提供持久记忆层的 Python 框架**

Memorizz 是一个 Python 框架，为持久化 agent 提供记忆管理：支持情景、语义、程序性、短期与共享五类记忆，按 agent/用户/会话隔离存储，可从本地文件系统起步，也可接 MongoDB、Oracle 或 Notion 加独立向量存储。通过 MemAgent/MemAgentBuilder 构建 agent，提供工具注册（含 MCP）、角色设定、多 agent 协作、主动式 prospection 循环、遗忘机制与技能蒸馏式持续学习。可作为 Codex 与 Claude Code 的记忆插件，提供 SDK、CLI、本地 Web UI 并可暴露为 MCP 服务器。需 Python 3.10+，许可为 PolyForm Noncommercial 1.0.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类记忆（情景/语义/程序性/短期/共享）按 agent、用户、会话隔离持久化
- 可插拔存储提供方：本地文件系统、MongoDB、Oracle、Notion+独立向量存储
- 持续学习循环把成功工具流程蒸馏为可复用技能，并支持记忆微调小型模型
- 可作为 Codex/Claude Code 记忆插件，通过 memorizz plugin install 安装

## 适用场景

- 为跨会话的对话 agent 添加长期记忆与历史检索
- 把文件和文件夹转成可语义检索的知识库供 agent 使用
- 为 Codex/Claude Code 编码会话保存项目事实与会话摘要
- 多 agent 协作时共享记忆并委托专项任务

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Memorizz is a Python framework that connects persistent memory, models, prompts,
> L53: Build persistent agents with `MemAgent` and `MemAgentBuilder`. Choose
> L78: - **Interfaces:** use the Python SDK, interactive CLI, local web UI, or expose

## 星数曲线

```mermaid
xychart-beta
    title "RichmondAlake/memorizz 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 774 --> 805
    line [776, 782, 787, 788, 789, 790, 791, 792, 791, 794, 795, 798, 801, 803, 803]
```

2026-11-07 776 → 2026-12-07 803（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `22457047bc96` · [字段定义](../../DATASET.md)*
