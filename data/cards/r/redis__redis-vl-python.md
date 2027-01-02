# redis/redis-vl-python

⭐ 437 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/redis/redis-vl-python) · [官网](https://docs.redisvl.com) · 组织维护

**构建 RAG 与 AI 应用的 Redis 向量检索 Python 客户端**

RedisVL 是基于 Redis 的 Python 客户端（MIT，需 Python>=3.11），提供索引管理、向量搜索、复杂过滤、混合检索（语义+BM25）等检索能力，以及语义缓存、嵌入缓存、LLM 记忆、语义路由等扩展模块。内置 rvl CLI 管理 Redis 索引，并提供 MCP 服务器将现有 Redis 索引暴露给 MCP 客户端（支持 stdio/Streamable HTTP/SSE 传输）。依赖外部 Redis 部署（云服务、Docker、Sentinel 或企业版）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向量搜索、混合检索与多类型过滤查询（VectorQuery/RangeQuery/HybridQuery 等）
- 语义缓存、嵌入缓存、LLM 记忆、语义路由四个扩展模块
- rvl CLI 索引管理与 MCP 服务器（多传输方式，可只读）
- 8+ 嵌入提供商 vectorizer 集成

## 适用场景

- 为 RAG 管道搭建实时向量检索与重排序
- 给 AI Agent 提供语义缓存与会话记忆
- 通过 MCP 让客户端检索/写入已有 Redis 索引

## 场景标签

`RAG` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L18: Redis Vector Library (RedisVL) is the production-ready Python client for AI applications built on Redis. **Lightnin
> L20: Perfect for building **RAG pipelines** with real-time retrieval, **AI agents** with memory and semantic routing, an
> L346: RedisVL includes an MCP server that lets MCP-compatible clients search or upsert data in one or more existing Redi

## 星数曲线

```mermaid
xychart-beta
    title "redis/redis-vl-python 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-18", "2026-12-22", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 434 --> 439
    line [435, 436, 437, 436, 437, 438, 437, 437]
```

2026-12-03 435 → 2027-01-02 437（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `68a6c6dee8e5` · [字段定义](../../DATASET.md)*
