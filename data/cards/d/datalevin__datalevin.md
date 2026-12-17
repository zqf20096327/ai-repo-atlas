# datalevin/datalevin

⭐ 1,504 · Clojure · EPL-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/datalevin/datalevin) · [官网](https://datalevin.org) · 个人维护

**支持内嵌 AI 推理的多模式 Datalog 数据库**

一个运行在 LMDB 派生存储之上的持久化 Datalog 数据库，提供多种使用形态：作为嵌入式库（类 SQLite）、网络化 client/server 模式（默认端口 8898，支持 Raft 高可用集群与 RBAC）以及 babashka pod。除 Datalog 查询（含成本优化器与递归规则）外，还可用作文档数据库、全文搜索引擎、向量数据库和 EDN 键值存储。AI 方面内置本地 MCP server，并通过内嵌 llama.cpp 支持库内嵌入与文本生成。提供 Java、Python、Node.js、Clojure 客户端库，安装以依赖方式加入项目。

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

- 内置 MCP server，支持库内嵌入与文本生成（内置 llama.cpp）
- 多种数据模式：Datalog、文档、向量、全文搜索、键值存储
- 嵌入式库、client/server（Raft 高可用 + RBAC）与 babashka pod 三种运行形态
- Java、Python、Node.js、Clojure 多语言支持

## 适用场景

- 在 Clojure/Java/Python 应用中嵌入管理应用状态
- 需要 Datalog 递归规则做图查询与演绎推理的场景
- 需要同时做全文搜索与向量检索的数据存储
- 通过 MCP server 让 AI 应用访问数据库

## 场景标签

`向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L91: Datalevin is also AI-native. It ships with a built-in local [MCP
> L85: Datalevin supports vector database features by integrating an
> L99: Datalevin can be used as a library, embedded in applications to manage state,

## 星数曲线

```mermaid
xychart-beta
    title "datalevin/datalevin 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-17"]
    y-axis "stars" 1493 --> 1505
    line [1495, 1494, 1496, 1498, 1499, 1500, 1501, 1502, 1503, 1504, 1504]
```

2026-11-18 1,495 → 2026-12-17 1,504（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3a39f05d9b4a` · [字段定义](../../DATASET.md)*
