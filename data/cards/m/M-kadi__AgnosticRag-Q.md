# M-kadi/AgnosticRag-Q

⭐ 35 · 推送 2026-11-18 · [GitHub](https://github.com/M-kadi/AgnosticRag-Q) · 个人维护

**面向企业的可配置多模态 RAG 与 Agentic 工作流平台**

以 FastAPI + Qdrant + Neo4j + Redis 构建的企业级 RAG 平台，整合多模态检索（文本/CSV/PDF/图像/音频）、GraphRAG 多跳推理、自然语言转 SQL（RagSQL）、LLM 后端智能路由、MCP 企业集成（Odoo、PostgreSQL、Telegram、Teams 等）与可视化工作流引擎（含 HITL 审批）。全部能力通过 JSON 配置驱动，可替换 LLM 提供商与检索策略而无需改业务代码，支持本地、本地部署与云端部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模态 RAG：BM25+稠密向量混合检索、重排序、ColQwen/ColPali 图像检索、Whisper+CLAP 音频检索
- GraphRAG 结合 Qdrant 语义向量与 Neo4j 知识图谱，提供 5+ 种查询策略
- RagSQL 用 GraphRAG 定位数据库 schema，SQLGlot 校验后经 SQLAlchemy/MCP 执行
- 配置驱动架构（rag_settings.json 等）与可插拔 LLM 提供商

## 适用场景

- 搭建企业智能助手与多模态文档检索系统
- 用自然语言查询 PostgreSQL 业务数据库
- 通过 Telegram/Teams/WhatsApp 接入企业知识库
- 编排带人工审批环节的 AI 业务流程

## 场景标签

`RAG` `知识图谱` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **AgnosticRag-Q** is a **cloud-agnostic, LLM-agnostic Agentic AI platform** integrating **Multi-Modal RAG, GraphRAG,
> L15: - **AgnosticRagRouter – Intelligent AI Routing:** Dynamically selects and orchestrates multiple RAG backends, Graph
> L136: - **Pluggable LLM Providers** including OpenAI, Gemini, Ollama, Hugging Face Transformers, and local models

## 星数曲线

```mermaid
xychart-beta
    title "M-kadi/AgnosticRag-Q 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-12-08"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-08 34 → 2026-12-08 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f4f6669e15e4` · [字段定义](../../DATASET.md)*
