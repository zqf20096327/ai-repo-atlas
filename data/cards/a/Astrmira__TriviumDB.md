# Astrmira/TriviumDB

⭐ 194 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/Astrmira/TriviumDB) · [官网](https://triviumdb.com) · 组织维护 · 中文 README

**为 Agent/RAG 提供向量、图、文档三模合一的嵌入式数据库**

用 Rust 编写的进程内嵌入式数据库引擎，在单一存储内核中原生融合稠密向量检索（自研 QuIVer ANN 与 Pelorus 双曲索引）、属性图谱与 JSON 文档，节点通过全局 NodeId 同时携带向量、倒排文本、元数据和边。提供 TQL 查询语言编排向量召回、图扩展、文本混合与图算法算子，支持 Python/Node.js/Rust 三语言绑定与多实例资源运行时。正式形态为嵌入式库，HTTP server 版为 nightly 预览；QuIVer 建议维度不超过 3072，历史磁盘格式需外部迁移工具升级。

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

- 单内核原生融合向量、属性图谱与文档，节点通过同一 NodeId 关联四类数据
- TQL 将向量召回、图扩展、BM25/AC 文本与 PageRank/Leiden 等图算法编排为算子
- 自研 QuIVer ANN 索引与 Pelorus 双曲索引，支持精确检索降级路径
- 提供 Python/Node.js/Rust 绑定、快照备份与共享 ResourceRuntime 多实例管理

## 适用场景

- 给 AI Agent 存对话记忆，向量匹配后沿人物/事件关系链扩散召回
- RAG 应用一库完成语义检索、上下文扩展与来源关系追溯
- 个人知识库同时支持语义搜索和知识图谱导航
- 小型推荐系统做「相似用户 + 社交圈」混合检索

## 场景标签

`Agent 记忆` `知识图谱` `RAG` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L15: > TriviumDB 为 Agent、RAG 和知识图谱应用提供进程内的向量、图与文档存储。宿主应用通过 Rust、Python 或 Node.js API 管理数据库实例、查询和持久化。
> L36: 我们的目标是成为 **AI 应用领域的 SQLite**：
> L44: - 🧠 **为 AI 而生** —— 可选启用“AC自动机+BM25稀疏文本”与“Dense Vector稠密向量”的**多路召回**来触发图谱扩散检索，并内置多层认知管线（FISTA / DPP / PPR）

## 星数曲线

```mermaid
xychart-beta
    title "Astrmira/TriviumDB 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02"]
    y-axis "stars" 193 --> 198
    line [194, 196, 197, 194, 194]
```

2026-11-23 194 → 2026-12-02 194（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `1b3d85004faa` · [字段定义](../../DATASET.md)*
