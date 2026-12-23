# datalevin/datalevin

⭐ 1,505 · Clojure · EPL-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/datalevin/datalevin) · [官网](https://datalevin.org) · 组织维护

**面向开发者的多模 Datalog 数据库（文档/图/向量/KV）**

以 Datalog 为查询语言的多范式数据库：内嵌使用（类似 SQLite）或客户端/服务器模式（Raft 高可用、RBAC）运行，支持 ACID 事务、全文搜索、向量检索、文档路径索引与 EDN 键值存储，内置本地 MCP 服务器并通过内置 llama.cpp 提供库内嵌入与文本生成。提供 Java/Python/Node.js/Clojure 客户端库，可通过 Maven/npm/PyPI/Clojars 安装，另提供商业支持渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | EPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器，支持库内嵌入与文本生成（llama.cpp）
- 同一引擎支持 Datalog、文档、图、向量与键值多种范式
- 客户端/服务器模式含 Raft 高可用与 RBAC
- 提供 Java/Python/Node.js/Clojure 多语言库

## 适用场景

- 在 Clojure 或 Python 应用中嵌入管理应用状态
- 需要 Datalog 递归规则做图查询与推理的场景
- 将数据库作为向量库与全文搜索引擎使用

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L91: Datalevin is also AI-native. It ships with a built-in local [MCP
> L99: Datalevin can be used as a library, embedded in applications to manage state,
> L103: cluster configuration with full-fledged role-based access control (RBAC); or it

## 星数曲线

```mermaid
xychart-beta
    title "datalevin/datalevin 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1493 --> 1506
    line [1494, 1496, 1498, 1499, 1500, 1501, 1502, 1503, 1504, 1505, 1505]
```

2026-11-24 1,494 → 2026-12-23 1,505（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `78a99d879b86` · [字段定义](../../DATASET.md)*
