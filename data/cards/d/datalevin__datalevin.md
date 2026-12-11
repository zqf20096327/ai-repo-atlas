# datalevin/datalevin

⭐ 1,503 · Clojure · EPL-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/datalevin/datalevin) · [官网](https://datalevin.org) · 组织维护

**给开发者的多模 Datalog 数据库，含向量与 AI 能力**

基于自维护 LMDB 分支的 Durable Datalog 数据库，提供 Datalog 查询、ACID 事务、成本优化器，并覆盖文档、KV、图、向量、全文检索多种范式。可作为库嵌入应用（类似 SQLite 的用法），也可运行客户端/服务器模式（默认端口 8898），支持 Raft 共识高可用与 RBAC。内置 MCP 服务器与 llama.cpp，支持库内嵌入和文本生成。Java、Python、Node.js、Clojure 客户端已发布到 Maven/npm/PyPI/Clojars。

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

- 多范式存储：Datalog/文档/KV/图/向量/全文检索
- 内置 MCP 服务器与 llama.cpp，支持库内嵌入和文本生成
- 嵌入式与客户端/服务器两种部署模式，支持 Raft 高可用与 RBAC
- Java、Python、Node.js、Clojure 多语言客户端

## 适用场景

- 在 Clojure 或 Python 应用中嵌入管理状态
- 需要图查询与递归规则推理的数据场景
- 为 AI 应用提供带向量检索和全文检索的存储层

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L33: **Datalevin** (/ˈdadə ˈlevən/, "levin" means "lightning") is a simple durable
> L85: Datalevin supports vector database features by integrating an
> L91: Datalevin is also AI-native. It ships with a built-in local [MCP
> L99: Datalevin can be used as a library, embedded in applications to manage state,

## 星数曲线

```mermaid
xychart-beta
    title "datalevin/datalevin 星数(近 10 点)"
    x-axis ["2026-11-12", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-11"]
    y-axis "stars" 1493 --> 1504
    line [1495, 1494, 1496, 1498, 1499, 1500, 1501, 1502, 1503, 1503]
```

2026-11-12 1,495 → 2026-12-11 1,503（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `d119143dc6ca` · [字段定义](../../DATASET.md)*
