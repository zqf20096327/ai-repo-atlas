# bigsk1/supa-crawl-chat

⭐ 31 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/bigsk1/supa-crawl-chat) · [官网](https://github.com/bigsk1/supa-crawl-chat/wiki/Supa-%E2%80%90-Crawl-%E2%80%90-Chat-Wiki) · 个人维护

**给开发者的网页爬取+向量搜索+RAG 对话一体化方案**

整合 Crawl4AI、Supabase/pgvector 与 LLM 的自托管应用：爬取网站或 sitemap，将内容做语义分块与向量化存入 Postgres，提供混合检索（HNSW 向量搜索与全文检索经 Reciprocal Rank Fusion 融合）、带引用来源的流式 RAG 对话、长期用户记忆、MCP server、REST API 与 Streamlit 数据浏览器。通过 docker compose 一键启动，可用 COMPOSE_PROFILES 选择 pgvector/Crawl4AI/Supabase/MCP 等可选服务；也支持 Python 3.12+ 与 Node 22 裸机运行。需至少一个 LLM 提供商的 API key。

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

- pgvector HNSW + Postgres 全文检索的 RRF 混合搜索
- 流式 RAG 对话带编号引用来源卡与长期用户偏好记忆
- MCP server 供 Claude Code/Claude Desktop 检索已爬站点
- docker compose 一键启动，profiles 按需选择服务

## 适用场景

- 把网站内容爬下来后做语义搜索与带引用的问答
- 自托管搭建基于 pgvector 的 RAG 知识库聊天
- 通过 MCP 让 Claude 客户端检索和发起爬取

## 场景标签

`网页抓取` `RAG` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L7: Introducing Supa-Crawl-Chat: A Comprehensive Web Crawling, Semantic Search, and AI-Driven Chat Solution with Supabas
> L17: - 💬 **Streaming RAG chat with citations** — answers stream token by token (Server-Sent Events) and come with number

## 星数曲线

```mermaid
xychart-beta
    title "bigsk1/supa-crawl-chat 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-11 31 → 2026-12-10 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `10a0b9d11209` · [字段定义](../../DATASET.md)*
