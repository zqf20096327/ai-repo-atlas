# bytechefhq/bytechef

⭐ 1,092 · Java · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/bytechefhq/bytechef) · [官网](https://www.bytechef.io) · 组织维护

**自托管/嵌入 SaaS 的开源 AI agent 与工作流自动化平台**

以工作流自动化为核心的 Java 平台，AI Agent 作为工作流中的一等步骤运行完整 agent 循环（模型选择、工具调用、执行、观察、下一步），支持持久化执行与中断恢复。提供可视化编辑器、250+ 连接器（同时作为 agent 工具与 MCP 工具）、13 个 LLM 提供商接入、12 种护栏、8 种记忆后端与 14 种向量存储。核心为 Apache 2.0，EE 版提供 Workflows-as-APIs、Git-native、AI Copilot、嵌入式 iPaaS 等能力。需 Docker 部署；知识库与 Copilot 需 PostgreSQL+pgvector，H2 仅用于评估且无迁移路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Agent 作为一等工作流步骤，运行完整 agent 循环，失败/暂停可从该步骤恢复
- 250+ 连接器同时充当 agent 工具与 MCP 工具，支持双向 MCP（消费与暴露）
- 13 个内置 LLM 提供商与 4 个聚合网关组件
- 12 种护栏（PII、越狱、NSFW、自定义规则等）与 14 种向量存储

## 适用场景

- 自托管搭建 AI agent 与工作流自动化，替代订阅制 SaaS 方案
- 将集成与 AI agent 嵌入自己的 SaaS 产品（嵌入式 iPaaS）
- 用 MCP 将自有工作流暴露给 Claude Desktop、Cursor 等客户端调用
- 构建带人工审批、中断恢复的长流程业务自动化

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: # **Open-source AI agents and workflow automation**
> L24: A drag-and-drop **AI Agent** component runs the full agent loop: model, tool selection, execution, observation, nex
> L127: - **Durable execution and orchestration** on the Atlas runtime: every task execution is persisted in Postgres, so 

## 星数曲线

```mermaid
xychart-beta
    title "bytechefhq/bytechef 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1063 --> 1094
    line [1065, 1066, 1068, 1069, 1068, 1069, 1071, 1072, 1073, 1074, 1076, 1080, 1088, 1090, 1092, 1092]
```

2026-12-03 1,065 → 2027-01-01 1,092（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `afe370c8fe5d` · [字段定义](../../DATASET.md)*
