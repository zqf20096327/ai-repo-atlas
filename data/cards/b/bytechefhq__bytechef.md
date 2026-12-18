# bytechefhq/bytechef

⭐ 1,069 · Java · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/bytechefhq/bytechef) · [官网](https://www.bytechef.io) · 组织维护

**开源 AI agent 与工作流自动化平台，可自托管或嵌入 SaaS**

低代码工作流自动化平台：拖拽式可视化编辑器（底层 JSON），将 AI Agent 作为工作流步骤运行完整 agent 循环（模型、工具选择、执行、观察、下一步），配合 250+ 连接器、Webhook/轮询/定时触发器、GraalVM 多语言代码节点、基于 Atlas 运行时的持久化执行（失败或暂停的运行从断点恢复）。面向需要自托管自动化或在自己的 SaaS 中嵌入集成能力的开发者与企业，核心为 Apache 2.0，另含企业版目录（EE）。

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

- AI Agent 作为一等工作流步骤，支持人审批暂停后从断点恢复
- 250+ 连接器，每个连接器同时是 agent 工具与 MCP 工具
- 13 个 LLM 提供商直连组件及 4 个聚合网关，支持本地 Ollama 免 key 接入
- 12 种 guardrails、8 种聊天记忆后端、14 个向量库及内置 RAG 组件

## 适用场景

- 自托管替代方案搭建 SaaS 应用间的自动化流程
- 在自己的 SaaS 产品中嵌入集成与 AI agent 能力（embedded iPaaS）
- 编排带人工审批与重试的业务流程 agent
- 将自有工作流通过 MCP server 暴露给 Claude Desktop/Cursor 等调用

## 场景标签

`工作流自动化` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L9: # **Open-source AI agents and workflow automation**
> L24: A drag-and-drop **AI Agent** component runs the full agent loop: model, tool selection, execution, observation, nex
> L127: - **Durable execution and orchestration** on the Atlas runtime: every task execution is persisted in Postgres, so 

## 星数曲线

```mermaid
xychart-beta
    title "bytechefhq/bytechef 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1060 --> 1070
    line [1063, 1061, 1062, 1063, 1065, 1066, 1065, 1066, 1068, 1069, 1068, 1069, 1069]
```

2026-11-19 1,063 → 2026-12-18 1,069（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d52b69441f05` · [字段定义](../../DATASET.md)*
