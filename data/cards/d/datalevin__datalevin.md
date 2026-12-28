# datalevin/datalevin

⭐ 1,507 · Clojure · EPL-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/datalevin/datalevin) · [官网](https://datalevin.org) · 组织维护

**给开发者提供支持 AI 内嵌能力的 Datalog 多模数据库**

基于 LMDB 分叉（DLMDB）构建的持久化 Datalog 数据库，支持多种使用形态：嵌入式库（类似 SQLite）、客户端/服务器模式（默认端口 8898，Raft 高可用集群与 RBAC）、babashka pod。内置 ACID 事务、全文本搜索引擎、SIMD 加速的向量索引；可存 JSON/EDN/Markdown 文档并自动按路径建索引。README 声明其为 AI-native：内置本地 MCP 服务器，并通过内置 llama.cpp 支持库内嵌入与文本生成。Java、Python、Node.js、Clojure 客户端库均已发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | EPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 Datomic 风格 Datalog 查询，自动选择索引与连接顺序
- 同一引擎覆盖关系、图、文档、KV、向量、全文检索多种范式
- 内置本地 MCP 服务器与 llama.cpp，支持库内嵌入和文本生成
- 嵌入式/客户端服务器/高可用集群三种部署形态，四语言客户端库

## 适用场景

- 在 Clojure/Java/Python/Node.js 应用中嵌入管理状态
- 需要 Datalog 递归规则做图查询与演绎推理的场景
- 单一数据库同时承载向量检索与全文检索
- 通过 MCP 服务器让 AI 应用读写数据库

## 场景标签

`向量数据库` `推理引擎` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L33: **Datalevin** (/ˈdadə ˈlevən/, "levin" means "lightning") is a simple durable
> L91: Datalevin is also AI-native. It ships with a built-in local [MCP
> L99: Datalevin can be used as a library, embedded in applications to manage state,

## 星数曲线

```mermaid
xychart-beta
    title "datalevin/datalevin 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-22", "2026-12-24", "2026-12-28"]
    y-axis "stars" 1498 --> 1508
    line [1499, 1500, 1501, 1502, 1503, 1504, 1505, 1507, 1507]
```

2026-11-29 1,499 → 2026-12-28 1,507（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b4d16c96242a` · [字段定义](../../DATASET.md)*
