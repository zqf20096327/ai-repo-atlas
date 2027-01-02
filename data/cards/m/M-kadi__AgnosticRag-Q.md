# M-kadi/AgnosticRag-Q

⭐ 35 · 推送 2026-12-30 · [GitHub](https://github.com/M-kadi/AgnosticRag-Q) · 个人维护

**面向企业的多模态 RAG 与 GraphRAG 智能体平台**

配置驱动的智能体 AI 平台，整合多模态 RAG（PDF/图片/音频/OCR，BM25+稠密混合检索）、基于 Qdrant+Neo4j 的 GraphRAG 多跳推理、自然语言转 SQL（SQLGlot 校验）、多后端智能路由、MCP 企业集成（Odoo、PostgreSQL、Telegram、WhatsApp、MS Teams）以及基于 LangGraph 的可视化工作流引擎（含 HITL 审批）。基于 FastAPI 构建，LLM 提供商可插拔（OpenAI/Gemini/Ollama/本地 Transformers），支持本地、本地部署与云端部署，附 Web/桌面 GUI 用于测试与配置生成。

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

- 多模态 RAG：文本/CSV/PDF/图片/音频摄取，混合检索与重排序
- GraphRAG 基于 Qdrant+Neo4j，支持多种查询策略与多跳推理
- RagSQL 自然语言转 SQL，SQLGlot 校验，支持 MCP 或 SQLAlchemy 执行
- AgnosticRagWorkflow 可视化工作流引擎，含 HITL 审批与执行历史

## 适用场景

- 搭建企业 AI 助手与智能文档搜索
- 用自然语言查询 PostgreSQL 数据库生成报表
- 通过 Telegram/WhatsApp/MS Teams 接入企业知识库问答
- 编排带人工审批环节的业务自动化流程

## 场景标签

`RAG` `知识图谱` `数据分析` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **AgnosticRag-Q** is a **cloud-agnostic, LLM-agnostic Agentic AI platform** integrating **Multi-Modal RAG, GraphRAG,
> L25: Built with **FastAPI, Qdrant, Neo4j, Redis, PostgreSQL, and Docker**, the platform supports **OpenAI, Google Gemini
> L143: - **Docker-Based Modular Deployment** for text, image, audio, CSV, GraphRAG, RagSQL, Router, MCP, and UI services

## 星数曲线

```mermaid
xychart-beta
    title "M-kadi/AgnosticRag-Q 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-12-03 35 → 2027-01-02 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4f78296addf1` · [字段定义](../../DATASET.md)*
