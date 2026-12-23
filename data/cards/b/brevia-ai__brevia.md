# brevia-ai/brevia

⭐ 32 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/brevia-ai/brevia) · [官网](http://docs.brevia.app) · 组织维护

**供开发者构建 RAG 与信息抽取应用的 API 框架**

Brevia 提供 RAG 应用完整 API 与信息抽取 API（摘要、自定义分析、异步后台操作），基于 LangChain 构建自定义工具逻辑、FastAPI 扩展端点、PostgreSQL+pgvector 作为向量数据库。需 Python 3.10+ 与 Poetry、PostgreSQL 14+，提供 Docker Compose 快速启动路径、官方 Admin UI（集合管理、chat 测试、聊天记录分析）、cookiecutter 项目模板、CLI 文档导入、集合导入/导出及基于 Bearer token 的 API 访问控制。由 Atlas S.r.l. 以 MIT 许可发布。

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

- 开箱即用的 RAG API 与信息抽取 API（摘要、音频转录、自定义分析）
- 基于 LangChain 可配置几乎任意主流 LLM，含 Ollama 本地模型集成示例
- PostgreSQL+pgvector 作向量数据库，提供 Docker Compose 一键启动与 PgAdmin
- 官方 Web Admin UI 与 cookiecutter 项目模板

## 适用场景

- 为文档集合搭建带 API 的 RAG 问答服务
- 对文档做摘要、音频转录等信息抽取处理
- 用本地 Ollama 模型构建私有化 RAG 应用

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L10: Brevia is an extensible API and framework for building Retrieval Augmented Generation (RAG) and Information Extract
> L19: * The popular LangChain framework, which you can use to create custom AI tools and logic
> L20: * The FastAPI framework to easily extend your application with new endpoints
> L21: * PostgreSQL with the `pg_vector` extension as a vector database

## 星数曲线

```mermaid
xychart-beta
    title "brevia-ai/brevia 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-24 32 → 2026-12-23 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b30f589bd12a` · [字段定义](../../DATASET.md)*
