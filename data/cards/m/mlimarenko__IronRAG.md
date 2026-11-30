# mlimarenko/IronRAG

⭐ 52 · Rust · MIT · 推送 2026-11-25 · [GitHub](https://github.com/mlimarenko/IronRAG) · 个人维护 · 中文 README

**自托管文档知识库：为团队和 AI agent 提供有出处的问答**

自托管的文档检索与接地问答系统：摄入文件、网页、API/MCP 及连接器数据，构建含实体与类型关系的知识图谱，通过向量、词法、图谱与事实四路混合检索生成带引用的回答。运行时为 Docker Compose（PostgreSQL+pgvector、Redis、后端、worker、前端）或 Kubernetes Helm；提供原生 MCP server（32 个工具），兼容 Claude Desktop、Cursor 等客户端；模型按八种用途绑定，支持多家 LLM 提供商。面向需要内部知识库与 agent 记忆的团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 MCP server 提供 32 个工具，兼容多种 MCP 客户端
- 四路混合检索（向量/词法/图谱/事实）与 chunk 级引用
- 按八种用途绑定模型，支持 OpenAI/DeepSeek/Ollama/LiteLLM 等提供商
- 多租户 IAM、作用域令牌与审计日志

## 适用场景

- 团队内部文档的检索与带出处问答
- 为 AI agent 提供可查询的知识与记忆服务
- 接入 Confluence/BookStack 等已有知识源做统一摄取

## 场景标签

`RAG` `知识图谱` `Agent 记忆` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Self-hosted document search and grounded answers for teams and AI agents.
> L43: - **Native MCP server** — 32 tools for documents, graph, web and connector ingest, IAM, and grounded `grounded_answ
> L44: - **Provider-agnostic AI** — OpenAI, DeepSeek, Qwen / DashScope, GPTunnel, OpenRouter, RouterAI, MiniMax, Ollama, L

## 星数曲线

```mermaid
xychart-beta
    title "mlimarenko/IronRAG 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-30"]
    y-axis "stars" 47 --> 53
    line [49, 48, 51, 52, 52]
```

2026-10-28 49 → 2026-11-30 52（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `88cf35c85d37` · [字段定义](../../DATASET.md)*
