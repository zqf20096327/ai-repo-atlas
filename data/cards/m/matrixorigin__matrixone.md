# matrixorigin/matrixone

⭐ 2,079 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/matrixorigin/matrixone) · [官网](https://docs.matrixorigin.cn/mo/en/) · 组织维护 · 中文 README

**内置向量检索与数据版本控制的分布式 HTAP 数据库**

MatrixOne 是用 Go 编写的分布式 HTAP 数据库，单一系统内提供 OLTP、OLAP、全文检索与向量检索（IVF/HNSW）。核心特色是 Git 式数据版本控制：毫秒级零拷贝快照、时间旅行查询、分支合并与即时回滚。兼容 MySQL 协议，现有工具与 ORM 可直接接入；支持 Docker、Kubernetes、二进制包、源码构建等多种部署方式，并提供 Python SDK。定位为智能体与应用的数据与记忆底座。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Git 式数据版本控制：快照、时间旅行、分支合并、即时回滚
- 内置 IVF/HNSW 向量检索与全文检索，单系统承载 HTAP+AI 负载
- 兼容 MySQL 协议，现有工具与 ORM 无需改代码接入
- 提供 Python SDK，支持 async/await、快照、PITR、账户管理

## 适用场景

- 为 AI 智能体提供带版本控制的数据与记忆存储
- 用一套数据库同时承载事务、分析、全文与向量检索，减少 ETL
- 构建 RAG 应用与语义搜索
- 数据迁移测试时在隔离分支中验证后一键回滚

## 场景标签

`RAG` `语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L56: At its core, MatrixOne is a **HTAP (Hybrid Transactional/Analytical Processing) database** with a hyper-converged *
> L78: Built-in vector search (IVF/HNSW) and full-text search. Build RAG apps and semantic search directly—no external vec
> L20:  ai-native

## 星数曲线

```mermaid
xychart-beta
    title "matrixorigin/matrixone 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2068 --> 2080
    line [2069, 2070, 2072, 2071, 2072, 2073, 2075, 2076, 2077, 2078, 2079, 2078, 2078]
```

2026-12-03 2,069 → 2027-01-02 2,078（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `daa365de2016` · [字段定义](../../DATASET.md)*
