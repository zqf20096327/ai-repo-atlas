# MemMachine/MemMachine

⭐ 3,102 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/MemMachine/MemMachine) · [官网](https://memmachine.ai) · 组织维护

**给 AI Agent 提供跨会话长期记忆存储与检索的基础设施**

面向 AI Agent 与 LLM 应用的开源长期记忆层，将对话上下文以图数据库（Neo4j）保存为情景记忆，将用户长期事实以 SQL 保存为画像记忆，通过 RESTful API、Python/TypeScript SDK 与 MCP Server 提供读写接口。支持与 LangChain、LangGraph、CrewAI、LlamaIndex、AWS Strands、n8n、Dify、FastGPT 等框架集成，可自托管、Docker 运行或使用托管服务。快速上手需先启动 MemMachine Server。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 情景记忆（图存储）与画像记忆（SQL）两种记忆类型
- 提供 Python SDK、RESTful API、TypeScript SDK 与原生 MCP Server 接口
- 与 LangChain/LangGraph/CrewAI/LlamaIndex/AWS Strands/n8n/Dify/FastGPT 集成
- LLM 无关：可与 OpenAI、Anthropic、Bedrock、Ollama 等配合

## 适用场景

- 让客服/CRM 类 Agent 跨会话记住客户历史与交易进展
- 为个人助手保存用户偏好与长期事实实现个性化
- 医疗、理财等需要追踪长期状态的多轮对话应用

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: MemMachine is an open-source **long-term memory layer** for AI agents and LLM-powered applications. It enables your
> L88: - **Developer-Friendly APIs**: Python SDK, RESTful API, TypeScript SDK, and MCP server interfaces
> L90: - **LLM Agnostic**: Works with OpenAI, Anthropic, Bedrock, Ollama, and any LLM provider

## 星数曲线

```mermaid
xychart-beta
    title "MemMachine/MemMachine 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 3096 --> 3106
    line [3097, 3099, 3101, 3102, 3103, 3104, 3105, 3099, 3101, 3102, 3103, 3102]
```

2026-12-02 3,097 → 2026-12-31 3,102（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `560b55cd99cd` · [字段定义](../../DATASET.md)*
