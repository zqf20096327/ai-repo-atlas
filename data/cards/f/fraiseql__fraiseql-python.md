# fraiseql/fraiseql-python

⭐ 23 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/fraiseql/fraiseql-python) · [官网](https://fraiseql.dev) · 个人维护

**面向 Python 开发者的 PostgreSQL 中心 GraphQL 框架**

以 PostgreSQL 为中心的 Python GraphQL 框架：用装饰器声明类型与操作，指向数据库视图与函数，经 FastAPI 输出带类型的 GraphQL API，无构建步骤与代码生成。内置 Rust 管线（fraiseql_rs）把 JSONB 直接转为 HTTP 响应，避免 N+1 与 Python 热路径序列化；读走 v_* 视图、写走 fn_* 函数（CQRS）。需要 Python 3.13/3.14 与 PostgreSQL 13+，仅支持 PostgreSQL（多数据库需另用其 v2 项目）。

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

- JSONB 经 Rust 管线直接转 HTTP，无 N+1 与热路径 Python 序列化
- 视图即契约的安全模型，读 v_* 视图、写 fn_* 函数（CQRS）
- pgvector 集成支持语义搜索与 RAG，6 种距离算子
- 50+ 校验标量类型与 CLI 工具链（init/dev/migrate/sbom 等）

## 适用场景

- 在既有 PostgreSQL 代码库上搭建 database-first 的 GraphQL API
- 需要多租户隔离与 JSON 吞吐的 API 服务
- 基于 pgvector 构建语义搜索或 RAG 后端
- 依赖 LLM 生成 SQL/Python 代码的团队避免专有 DSL

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: **A Python GraphQL framework for PostgreSQL.** Declare types and operations with
> L115: - **Vector search** — pgvector integration for semantic
> L75: or lean on LLMs for code generation — SQL and Python are well-trained, and there is

## 星数曲线

```mermaid
xychart-beta
    title "fraiseql/fraiseql-python 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-26 23 → 2026-12-25 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cad6899fd40e` · [字段定义](../../DATASET.md)*
