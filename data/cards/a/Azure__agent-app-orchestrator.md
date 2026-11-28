# Azure/agent-app-orchestrator

⭐ 108 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/Azure/agent-app-orchestrator) · [官网](https://aka.ms/agentlz) · 组织维护

**为 Azure Agent Landing Zone 编排多 agent 的 Python 服务**

基于 Microsoft Agent Framework（Python 3.12）的 agent 编排服务，属于 Agent Landing Zone 架构的一部分。定义了 `agent-lz-conversation` 与需人工审核的 `agent-lz-research-review` 两个 graph，部署于 Hosted 或 Container Apps，支持可选的检索（RAG）与独立的 MCP 工具，面向需要知识接地、NL2SQL 与 MCP 工具的对话式体验。文档不在此仓库维护，而是集中在 Azure/AI-Landing-Zones 的 main 分支。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Microsoft Agent Framework 的 Python 3.12 运行时
- 定义 conversation 与人工审核 research-review 两种 graph
- 支持可选检索与独立 MCP 工具
- 部署于 Azure Hosted 或 Container Apps

## 适用场景

- 在 Agent Landing Zone 中搭建多 agent 对话服务
- 需要知识接地与 NL2SQL 能力的企业对话体验
- 带人工审核环节的 agent 研究流程

## 场景标签

`多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: The Python 3.12 native Microsoft Agent Framework runtime for
> L6: on Hosted or Container Apps, with optional retrieval and independent MCP tools.

## 星数曲线

```mermaid
xychart-beta
    title "Azure/agent-app-orchestrator 星数(近 6 点)"
    x-axis ["2026-10-26", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-28"]
    y-axis "stars" 105 --> 109
    line [106, 107, 106, 107, 108, 108]
```

2026-10-26 106 → 2026-11-28 108（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `f82635e93457` · [字段定义](../../DATASET.md)*
