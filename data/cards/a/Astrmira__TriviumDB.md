# Astrmira/TriviumDB

⭐ 196 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/Astrmira/TriviumDB) · [官网](https://triviumdb.com) · 个人维护 · 中文 README

**面向 Agent/RAG 的嵌入式向量×图×文档三模数据库引擎**

纯 Rust 编写的嵌入式数据库内核，将向量检索、属性图谱与文档型元数据融合在同一存储中，宿主应用通过 Rust、Python 3.9–3.15 或 Node.js API 管理实例、查询与持久化。提供 TQL 查询语言编排向量召回、属性索引、图扩展与聚合，内置 PageRank、Leiden 等图算法与自研 ANN 索引 QuIVer（维度上限 3072）及双曲索引 Pelorus；支持 WAL、快照备份与共享只读打开。正式形态为进程内库，另提供 nightly 预览的 HTTP 服务端版，声明仅供尝鲜。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单内核融合向量、图与文档三种存储与查询路径
- TQL 管道式查询语言与确定性 Cascades 优化器
- 自研 ANN 索引 QuIVer 与双曲向量索引 Pelorus
- ResourceRuntime 多实例配额、诊断、受控关闭与快照

## 适用场景

- 给 AI Agent 做长期记忆：对话节点+关系图+语义召回
- RAG 场景下用向量+图扩展一次查询拿到上下文
- 个人知识库语义搜索+图谱导航双模式
- 游戏 NPC 或小型推荐系统的认知/召回引擎

## 场景标签

`Agent 记忆` `知识图谱` `RAG` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L15: > TriviumDB 为 Agent、RAG 和知识图谱应用提供进程内的向量、图与文档存储。宿主应用通过 Rust、Python 或 Node.js API 管理数据库实例、查询和持久化。
> L36: 我们的目标是成为 **AI 应用领域的 SQLite**：
> L137: > 🧪 **尝鲜：HTTP 服务端版（nightly）** —— TriviumDB 的正式产品形态始终是**嵌入式数据库**（进程内 Library，即装即用，无需部署）。仓库中的 `triviumdb-server` 提供了

## 星数曲线

```mermaid
xychart-beta
    title "Astrmira/TriviumDB 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-07", "2026-12-15", "2026-12-17"]
    y-axis "stars" 193 --> 198
    line [194, 196, 197, 194, 195, 196, 196]
```

2026-11-23 194 → 2026-12-17 196（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `afd34e67413a` · [字段定义](../../DATASET.md)*
