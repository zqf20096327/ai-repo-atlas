# alphasecio/langchain-examples

⭐ 553 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/alphasecio/langchain-examples) · [官网](https://go.alphasec.io/langchain-examples) · 个人维护

**四合一 LangChain Streamlit 应用：网页研究、摘要、新闻摘要、文档问答**

单个 Streamlit 应用集成四个 LangChain 工具：带引用来源的网页研究 agent、文本/网页/PDF 摘要、主题新闻摘要、以及基于向量库的文档问答（页面级引用）。向量存储默认用 Postgres+pgvector，可切换 Pinecone；网页搜索支持 Tavily、Exa、Firecrawl 等多个服务商，API key 可由服务端环境变量或浏览器侧边栏提供。提供 Railway 一键部署模板，也可在任意 VPS 用 Docker 运行；服务器端存放 key 时需设置 APP_PASSWORD 保护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个工具：Web Research、Summarize、News Digest、Chat with Docs
- 向量库可选项：Postgres+pgvector（默认）或 Pinecone
- 支持 8 个网页搜索服务商，key 可服务端或会话侧栏两种方式提供
- Railway 部署模板 + Docker 本地运行路径

## 适用场景

- 部署一个带来源引用的网络研究问答助手
- 搭建个人 PDF/Markdown 文档库并对话提问
- 生成任意主题的新闻摘要简报

## 场景标签

`文档问答` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L19: A single Streamlit app with four practical LangChain tools, using OpenAI models, your choice of web search provider
> L23: |🔎 **Web Research**|An agent that searches the web, reads pages and answers with cited sources.|
> L26: |📚 **Chat with Docs**|Stores PDF, text and Markdown files in a vector store (Postgres with pgvector, or Pinecone) a

## 星数曲线

```mermaid
xychart-beta
    title "alphasecio/langchain-examples 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-24"]
    y-axis "stars" 550 --> 554
    line [551, 552, 551, 552, 553, 553]
```

2026-11-25 551 → 2026-12-24 553（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6abbb5504475` · [字段定义](../../DATASET.md)*
