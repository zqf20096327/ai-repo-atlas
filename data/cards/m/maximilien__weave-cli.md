# maximilien/weave-cli

⭐ 35 · Go · MIT · 推送 2026-12-07 · [GitHub](https://github.com/maximilien/weave-cli) · [官网](https://github.com/maximilien/weave-cli) · 个人维护

**统一管理 11 种向量数据库集合与文档的 Go CLI，含 AI Agent 模式**

面向开发与调试场景的向量数据库命令行工具，用 Go 编写为单一二进制。提供集合与文档的查看、列表、创建、删除、语义搜索，支持 Weaviate、Qdrant、Milvus、Chroma 等 11 个后端及抽象层。嵌入支持 OpenAI、sentence-transformers、Ollama 三种 provider，含本地免费选项。附带自然语言 REPL 的 AI Agent 模式、schema 与分块建议、PDF 处理、S3/MinIO 外部存储与备份恢复、Prometheus 监控。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 11 个向量数据库后端的统一 CLI 与抽象层
- 3 种嵌入 provider，含本地免费方案（sentence-transformers/Ollama）
- AI Agent REPL 模式提供 schema 与分块建议
- S3/MinIO 外部存储处理大图与 PDF，支持远程备份恢复

## 适用场景

- 在开发调试中跨多个向量数据库查看、增删集合与文档
- 为 RAG 应用生成文档嵌入与分块策略建议
- 向量数据库备份、恢复与跨库迁移
- 用自然语言 REPL 查询与管理向量数据

## 场景标签

`向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: A fast, AI-powered command-line (CLI) tool for managing your vector database (VDBs).
> L20: Weave CLI supports **11 vector databases**. Choose the one that
> L256: - 🔌 **Extensible** - Vector database abstraction layer supporting multiple
> L294: - **🤖 AI Agents** - REPL mode with natural

## 星数曲线

```mermaid
xychart-beta
    title "maximilien/weave-cli 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-12 35 → 2026-12-11 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `b847da932804` · [字段定义](../../DATASET.md)*
