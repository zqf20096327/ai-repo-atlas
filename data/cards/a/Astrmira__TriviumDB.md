# Astrmira/TriviumDB

⭐ 196 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/Astrmira/TriviumDB) · [官网](https://triviumdb.com) · 个人维护 · 中文 README

**给 Agent/RAG 应用用的向量·图·文档三合一嵌入式数据库**

用纯 Rust 编写的嵌入式三模数据库引擎，在单一存储内核中原生融合向量检索、属性图谱和文档型元数据，每个节点同时拥有向量、JSON 文档、稀疏文本和图关系。提供 Rust、Python、Node.js 三语言 API 和 TQL 查询语言，可编排向量召回、图扩展、文本 BM25/AC 召回与图算法。自研 QuIVer ANN 索引（维度上限 3072，小规模走精确 BruteForce），另有 Pelorus 双曲索引。通过 pip/npm/cargo 安装，附带预编译二进制；另有 nightly 状态的 HTTP server 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 向量、图、文档在单一存储内核中原生融合，节点经全局 NodeId 关联
- TQL 查询语言可编排向量召回、图扩展、属性索引、图算法与重排
- 自研 QuIVer ANN 索引与 BruteForce 双引擎按维度和节点数自动切换
- 提供 Python/Node.js/Rust 三语言 SDK 与 ResourceRuntime 多实例管理

## 适用场景

- 为 AI Agent 构建长期记忆：对话存节点、建关系边、向量加图扩散召回
- RAG 应用中混合语义检索与知识图谱导航
- 个人知识库的语义搜索加图谱浏览
- 小型推荐系统的相似检索与关系召回

## 场景标签

`Agent 记忆` `知识图谱` `RAG` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L15: > TriviumDB 为 Agent、RAG 和知识图谱应用提供进程内的向量、图与文档存储。宿主应用通过 Rust、Python 或 Node.js API 管理数据库实例、查询和持久化。
> L36: 我们的目标是成为 **AI 应用领域的 SQLite**：
> L44: - 🧠 **为 AI 而生** —— 可选启用“AC自动机+BM25稀疏文本”与“Dense Vector稠密向量”的**多路召回**来触发图谱扩散检索，并内置多层认知管线（FISTA / DPP / PPR）

## 星数曲线

```mermaid
xychart-beta
    title "Astrmira/TriviumDB 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-07", "2026-12-15", "2026-12-20"]
    y-axis "stars" 193 --> 198
    line [194, 196, 197, 194, 195, 196, 196]
```

2026-11-23 194 → 2026-12-20 196（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `70bc45b7320b` · [字段定义](../../DATASET.md)*
