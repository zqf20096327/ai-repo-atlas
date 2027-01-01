# LibreChat-AI/rag-api

⭐ 938 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/LibreChat-AI/rag-api) · [官网](https://librechat.ai/) · 组织维护

**面向 LibreChat 的 ID 级 RAG 检索 API（FastAPI+pgvector）**

以 FastAPI 异步实现的 RAG 后端服务，将 Langchain 与 PostgreSQL/pgvector 结合，按 file_id 组织文档嵌入，提供文档的添加、检索与删除接口，支持文件级元数据联合查询。主要用途是与 LibreChat 集成，也可用于其他按 ID 索引的场景。README 详细说明了所有权范围（owner scope）安全机制、JWT 签名密钥配置及从旧版本升级的注意事项。安装方式包括 Docker Compose 与本地 pip + uvicorn。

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

- 按 file_id 组织嵌入，支持文件级定向检索
- 基于调用者所有权的作用域过滤，查询前裁剪 chunk 集合
- 支持 entity_id 绑定 agent 知识库所有权与 JWT entities claim 校验
- Docker Compose 一键启动 API 与 pgvector 数据库

## 适用场景

- 为 LibreChat 提供文件上传与 RAG 检索后端
- 按文件 ID 管理嵌入文档的增删查
- 为 agent 知识库提供实体级所有权隔离的向量检索

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L4: This project integrates Langchain with FastAPI in an Asynchronous, Scalable manner, providing a framework for docume
> L6: Files are organized into embeddings by `file_id`. The primary use case is for integration with LibreChat, but this s
> L191: - **Run API**:

## 星数曲线

```mermaid
xychart-beta
    title "LibreChat-AI/rag-api 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 927 --> 939
    line [928, 929, 930, 931, 932, 933, 934, 935, 936, 938, 938]
```

2026-12-02 928 → 2027-01-01 938（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `97b264d60359` · [字段定义](../../DATASET.md)*
