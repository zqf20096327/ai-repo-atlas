# doganarif/vectordb

⭐ 13 · Python · 推送 2026-12-13 · [GitHub](https://github.com/doganarif/vectordb) · 个人维护

**为开发者提供内存向量检索的数据库，带 REST API 与 Python SDK**

以内存存储实现的向量数据库，数据按 Library→Document→Chunk 层级组织；支持 Linear、KD-Tree、LSH 三种可插拔索引算法，余弦相似度与欧氏距离两种度量，以及按元数据过滤搜索结果。通过 FastAPI 提供 CRUD、索引、搜索、快照持久化与嵌入生成的 REST 接口，附带 Python SDK、Docker 部署与健康检查。限制：默认内存仓库为每进程独立，不适用于多 worker 部署，生产环境需自行接入文件、PostgreSQL 或 Redis 等共享存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Linear/KD-Tree/LSH 三种可插拔索引算法，支持余弦与欧氏距离（各有组合限制）
- FastAPI REST API 覆盖 CRUD、搜索、快照备份恢复与嵌入生成
- 自带 Python SDK 客户端库与 Postman collection
- 自定义读写锁实现线程安全的并发操作

## 适用场景

- 为 RAG 应用自建向量检索后端
- 本地或内网部署轻量向量搜索服务
- 学习对比不同向量索引算法的复杂度与适用度量

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L5: In-memory vector database with pluggable indexing algorithms, metadata filtering, and a FastAPI-based REST API.
> L19: - RESTful API: Full CRUD operations via FastAPI
> L113: The default in-memory repository is **per-process** and not suitable for multi-worker deployments. When running wi

## 星数曲线

```mermaid
xychart-beta
    title "doganarif/vectordb 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-23", "2026-12-31"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-02 12 → 2026-12-31 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `836a898b98b4` · [字段定义](../../DATASET.md)*
