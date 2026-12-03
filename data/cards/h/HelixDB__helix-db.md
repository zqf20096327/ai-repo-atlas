# HelixDB/helix-db

⭐ 6,335 · Rust · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/HelixDB/helix-db) · [官网](https://helix-db.com) · 组织维护

**面向 AI 应用的内置向量与全文检索的 Rust 图数据库**

用 Rust 编写的开源（Apache 2.0）OLTP 图数据库，在对象存储之上支持实体、关系、嵌入与文本的单一事务引擎，可同时做图遍历、ANN 向量检索与 BM25 全文检索。提供 CLI 安装、本地/嵌入式/云三种部署方式，Docker 或 Podman 启动本地实例；通过 Rust/TypeScript/Python/Go 四种 SDK 发送 JSON 查询，源码构建还支持 openCypher 读取与 CRUD。README 声明用途集中于 AI 应用的长期记忆、GraphRAG 与混合 RAG 及知识图谱。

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

- 图遍历预过滤的向量近似最近邻检索，向量作为节点/边属性原生索引
- 一条查询可组合图遍历、向量相似与 BM25 关键词检索
- 提供嵌入式模式、本地服务器（内存/磁盘/S3 兼容存储）与托管云部署
- helix chef 安装查询技能与文档 MCP 并交由编码代理构建应用

## 适用场景

- 为 AI 应用存储和检索长期 agent 记忆
- 搭建 GraphRAG 或混合 RAG 的检索后端
- 构建关联文档、人员与决策的内部知识图谱

## 场景标签

`Agent 记忆` `知识图谱` `RAG` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L17: HelixDB is an open-source (Apache 2.0) graph database with native vector search and BM25
> L179: Memory and retrieval for AI applications: long-term agent memory, GraphRAG and hybrid RAG, and
> L87: Write queries with an SDK and send them to a running instance through `POST /v2/query`. There is

## 星数曲线

```mermaid
xychart-beta
    title "HelixDB/helix-db 星数(近 25 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 6225 --> 6345
    line [6255, 6256, 6263, 6235, 6274, 6281, 6282, 6287, 6290, 6294, 6296, 6298, 6301, 6305, 6304, 6308, 6309, 6311, 6313, 6315, 6324, 6323, 6327, 6329, 6335]
```

2026-10-31 6,255 → 2026-12-03 6,335（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `6504a590ad35` · [字段定义](../../DATASET.md)*
