# fraiseql/fraiseql-python

⭐ 23 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/fraiseql/fraiseql-python) · [官网](https://fraiseql.dev) · 个人维护

**以 PostgreSQL 为中心的 Python GraphQL 框架，面向后端开发者**

用装饰器声明类型与操作，指向 PostgreSQL 视图与函数，通过 FastAPI 提供类型化 GraphQL API，无构建步骤、无代码生成。核心机制：PostgreSQL 返回 JSONB，内置 Rust 管线（fraiseql_rs）在热路径上完成字段选择与响应转换；读走 v_* 视图、写走 fn_* 函数（CQRS），视图本身即安全契约。要求 Python 3.13/3.14 与 PostgreSQL 13+，仅支持 PostgreSQL。安全功能（RLS、限流、CSRF 等）中部分配置项未强制执行，README 明示使用前需自行核查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSONB + Rust 管线热路径，无 N+1 与 Python 序列化开销
- 视图即契约的结构化安全模型，读写分离（CQRS）
- pgvector 集成支持语义搜索与 RAG（6 种距离算子）
- CLI 覆盖 init/dev/migrate/sbom 等 10 个子命令

## 适用场景

- 为已有 PostgreSQL 的 Python 代码库提供 database-first GraphQL API
- 多租户 SaaS 后端（RLS 隔离）
- 基于 pgvector 的语义搜索/RAG API 服务

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: **A Python GraphQL framework for PostgreSQL.** Declare types and operations with
> L115: - **Vector search** — pgvector integration for semantic
> L78: **Look elsewhere if you** need a database other than PostgreSQL (that is v2), do not

## 星数曲线

```mermaid
xychart-beta
    title "fraiseql/fraiseql-python 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-03 23 → 2027-01-02 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `186b1ed7ee21` · [字段定义](../../DATASET.md)*
