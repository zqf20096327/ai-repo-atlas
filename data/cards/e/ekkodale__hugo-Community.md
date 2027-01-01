# ekkodale/hugo-Community

⭐ 15 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/ekkodale/hugo-Community) · [官网](https://hugo.ekkodale.com/) · 组织维护

**自托管企业知识库 AI 助手，带引用回答文档问题**

hugo Community 是运行在自有基础设施上的企业知识 AI 助手部署栈：通过 Airflow 管道读取 SharePoint、BookStack 与本地 Markdown 文件，经 Docling 转换、嵌入后存入 Qdrant，形成可检索知识库；聊天基于 Open WebUI，回答附原始文档引用。模型访问经 LiteLLM 网关，由部署者决定数据流向；附带 Keycloak 登录、Langfuse 追踪、n8n 自动化与 hugoMCP 工具服务。需 Docker Compose v2 与模型供应商 API key；本地嵌入/重排模型需 GPU 或大内存（仅嵌入即超 20 GB）。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Airflow+Docling+Qdrant 文档摄取管道，支持 SharePoint/BookStack/Markdown
- LiteLLM 网关前置 Azure OpenAI、Gemini 等供应商
- hugoMCP 提供 search_knowledge 工具，可被任意 MCP 客户端调用
- Keycloak 统一登录与 Langfuse 全链路模型调用追踪

## 适用场景

- 在公司内网自托管一套带引用的知识问答助手
- 把 SharePoint/BookStack 文档转成可检索知识库
- 通过 LiteLLM 网关控制哪些供应商接触哪些数据
- 向其他 MCP 客户端暴露知识库检索工具

## 场景标签

`RAG` `AI 助手` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: > An AI assistant for your company's knowledge that runs on your own infrastructure. Version 2026.07.
> L9: hugo brings a chat interface and your documents together. It reads your sources (SharePoint, BookStack, Markdown fil
> L17: |Data ingestion|Airflow pipelines for SharePoint, BookStack and local Markdown files: Docling converts documents, c

## 星数曲线

```mermaid
xychart-beta
    title "ekkodale/hugo-Community 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f9ffa0361ed0` · [字段定义](../../DATASET.md)*
