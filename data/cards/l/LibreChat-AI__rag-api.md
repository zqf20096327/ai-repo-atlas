# LibreChat-AI/rag-api

⭐ 938 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/LibreChat-AI/rag-api) · [官网](https://librechat.ai/) · 组织维护

**面向 LibreChat 的基于 ID 的 RAG 文档索引检索 API**

以 FastAPI 异步实现的 RAG 后端服务，将 Langchain 与 PostgreSQL/pgvector 结合，按 file_id 组织文档嵌入，提供文档的添加、检索、删除接口，支持查询与重排序方法、嵌入模型和向量存储的可演进设计。主要用途是与 LibreChat 集成，也可用于其他基于 ID 的场景。本次版本重点修复了此前路由缺少属主范围校验的问题：所有读写路由基于已验证 token 解析 caller 的 owner 集合并作用于存储查询，并引入 RAG_JWT_SECRET 与 entities claim 机制，同时给出升级与存量数据迁移步骤。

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

- 按 file_id 组织嵌入的文档管理 API（增/查/删）
- 基于 token 属主范围的检索授权：查询前即限定 chunk 读写范围
- 支持 RAG_JWT_SECRET 签名与 entities claim 绑定实体属主
- 提供 Docker Compose 与本地 pip 两种运行方式，含 lite 依赖集

## 适用场景

- 为 LibreChat 部署提供文件级嵌入的 RAG 后端
- 多用户环境下按属主隔离文档检索与删除
- 以 PostgreSQL/pgvector 作为向量库自建 ID 检索服务

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L4: This project integrates Langchain with FastAPI in an Asynchronous, Scalable manner, providing a framework for docume
> L6: Files are organized into embeddings by `file_id`. The primary use case is for integration with LibreChat, but this s
> L13: - **Document Management**: Methods for adding, retrieving, and deleting documents.

## 星数曲线

```mermaid
xychart-beta
    title "LibreChat-AI/rag-api 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-31"]
    y-axis "stars" 927 --> 939
    line [928, 929, 930, 931, 932, 933, 934, 935, 936, 938]
```

2026-12-01 928 → 2026-12-31 938（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `71a077355822` · [字段定义](../../DATASET.md)*
