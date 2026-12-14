# NodeDB-Lab/nodedb

⭐ 261 · Rust · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/NodeDB-Lab/nodedb) · [官网](https://nodedb.dev) · 组织维护

**给 AI agent 提供多模型记忆与存储的数据库引擎**

面向 AI agent 的记忆与存储引擎，将向量、图、文档、列式、时序、空间、KV、全文八类引擎合并到同一存储核心与查询规划器，进程内无网络跳转。以服务器形态（Origin，含分布式 Multi-Raft）与嵌入式库形态（NodeDB-Lite，支持手机/浏览器 WASM）运行，两者通过 CRDT 离线同步。兼容 PostgreSQL wire 协议，可用 psql 或任意 PostgreSQL 客户端连接，另提供 HTTP/REST、RESP、ILP 等六种协议。当前为 public beta（v0.7.0），协议与磁盘格式在 minor 版本间仍会变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 八类引擎共享一个存储核心与身份空间，单查询跨语义/图/全文
- 嵌入式与服务器两种形态，CRDT 离线同步多端收敛
- PostgreSQL wire 协议兼容，psql 直接连接
- RBAC、行级安全、审计日志、多租户加密等安全机制

## 适用场景

- 为本地或边缘设备上的 agent 提供嵌入式记忆存储
- 用一套引擎替代向量库+图库+文档库的组合部署
- 离线优先应用：本地写入、联网后 CRDT 同步到服务器
- 按 AI Patterns 文档搭建 RAG、GraphRAG、agent memory 等场景

## 场景标签

`Agent 记忆` `知识图谱` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The memory and storage engine for AI agents — from the edge to the cloud.
> L37: AI agents need memory: what they were told, how facts relate, what happened when, and what matters right now. The u
> L45: - **PostgreSQL wire protocol.** Connect with `psql` or any PostgreSQL client library. Standard SQL with engine-spec

## 星数曲线

```mermaid
xychart-beta
    title "NodeDB-Lab/nodedb 星数(近 12 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 245 --> 262
    line [246, 247, 248, 249, 252, 254, 257, 258, 259, 260, 261, 261]
```

2026-11-15 246 → 2026-12-14 261（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `181373038675` · [字段定义](../../DATASET.md)*
