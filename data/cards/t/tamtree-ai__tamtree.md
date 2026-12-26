# tamtree-ai/tamtree

⭐ 4 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/tamtree-ai/tamtree) · [官网](https://www.tamtree.io) · 组织维护

**面向 AI agent 的自托管工作流编排：持久运行+人工审批**

Tamtree 是一个 agent-first 的工作流编排器：在可视化编辑器中构建流水线与 agent 编组，可在任意关键步骤暂停等待人工审批；基于 Temporal 实现持久化运行，可在重启后存活并等待 webhook 数天；提供 guardrails、评估门禁、MCP 双向支持（agent 调用 MCP 服务器，也可将自身流程作为 MCP 服务器暴露）、触发器、Python/JavaScript 代码步骤、知识库与 REST API。通过 Docker Compose 一键脚本安装，可捆绑 Ollama 在本地无 API key 运行模型。FSL-1.1-ALv2 许可（两年后转 Apache-2.0），1.0 之前。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 Temporal 的持久化运行，可在重启/部署后存活并等待数天
- 人工审批步骤与 guardrails/评估门禁机制
- MCP 双向支持：agent 使用 MCP 工具，也可作为 MCP 服务器暴露流程
- 内置 Composer 可按描述生成工作流，支持捆绑 Ollama 本地模型

## 适用场景

- 退款审批等需要人工介入的 agent 工作流
- 带评估门禁的 LLM 应用发布流程
- 搭建多 agent 协作（lead agent 委派成员 agent）的自动化
- 将内部流程作为 MCP 服务器暴露给其他 agent

## 场景标签

`多智能体` `工作流自动化` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L23: **Tamtree** is an agent-first workflow orchestrator. Build pipelines and AI
> L137: - **Runs that don't get lost.** Every workflow runs on
> L144: - **MCP both ways.** Agents use MCP servers as tools, and Tamtree serves your

## 星数曲线

```mermaid
xychart-beta
    title "tamtree-ai/tamtree 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2a0481b859b4` · [字段定义](../../DATASET.md)*
