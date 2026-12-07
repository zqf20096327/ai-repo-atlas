# datalevin/datalevin

⭐ 1,502 · Clojure · EPL-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/datalevin/datalevin) · [官网](https://datalevin.org) · 组织维护

**面向开发者的多范式 Datalog 数据库，支持向量与全文检索**

Datalevin 是一个持久化 Datalog 数据库，支持 Datomic 风格查询语言、ACID 事务（基于 LMDB 的 fork），并可作为文档库、键值存储、图数据库、向量数据库与全文搜索引擎使用。可嵌入应用（类 SQLite）或以客户端/服务器模式运行（默认端口 8898），支持 Raft 高可用集群与 RBAC。内置 MCP 服务器与 llama.cpp，支持库内嵌入和文本生成。提供 Java/Python/Node.js/Clojure 客户端，并已在 Juji、Roam Research 等公司生产使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | EPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 Datalog、键值、文档、图、向量、全文搜索多种数据范式
- 内置 MCP 服务器与 llama.cpp，支持库内嵌入与文本生成
- 支持嵌入运行、客户端/服务器模式与 Raft 高可用集群
- 提供 Java、Python、Node.js、Clojure 及 babashka pod 多种使用方式

## 适用场景

- 为 Clojure/Java/Python 应用提供嵌入式持久化存储
- 作为向量数据库与全文搜索引擎支撑检索场景
- 运行需要 ACID 事务与高可用的客户端/服务器数据库集群

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L91: Datalevin is also AI-native. It ships with a built-in local [MCP
> L92: server](doc/mcp.md). Datalevin supports in-DB embedding and text generation with
> L85: Datalevin supports vector database features by integrating an

## 星数曲线

```mermaid
xychart-beta
    title "datalevin/datalevin 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-05", "2026-12-07"]
    y-axis "stars" 1487 --> 1503
    line [1488, 1494, 1495, 1494, 1496, 1498, 1499, 1500, 1501, 1502]
```

2026-11-07 1,488 → 2026-12-07 1,502（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `95ff027086fc` · [字段定义](../../DATASET.md)*
