# linkml/linkml-store

⭐ 29 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/linkml/linkml-store) · [官网](https://linkml.io/linkml-store) · 组织维护

**面向 AI 就绪数据管理的多后端统一存取层**

LinkML-Store 在 DuckDB、MongoDB、Neo4j、文件系统等多种后端之上提供统一抽象层，支持通用查询、索引与存储操作；在 CRUD 之上扩展 Search（关键词、LLM 向量嵌入搜索）与 Inference（规则推理、RAG、统计推断），并通过底层 LinkML 提供结构与语义约束校验。提供 CLI、Python API、FastAPI Web 接口与 Streamlit 应用，附带可安装到 codex/claude-code 的 agent skill。README 声明项目仍在重构，API 与命令行选项可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多后端适配器统一接口：MongoDB/DuckDB/Neo4j/Solr/Bigtable/Ibis/文件系统
- CRUDSI 模式：在 CRUD 基础上加入 Search 与 Inference
- LLM 嵌入语义搜索无需专用向量数据库
- 基于 LinkML 的结构与语义约束校验

## 适用场景

- 用统一接口在多种数据库后端间存取和查询数据
- 对已有数据集合做语义搜索而不引入向量数据库
- 对数据执行校验、修复与缺失值推断
- 为 agent 安装 linkml-store 工作流技能

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: An AI-ready data management and integration platform. LinkML-Store
> L68: LinkML-Store adds **Search** and **Inference** to this pattern, making it **CRUDSI**.
> L75:  * Search using LLM Vector embeddings (*without* a dedicated vector database)

## 星数曲线

```mermaid
xychart-beta
    title "linkml/linkml-store 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-25", "2027-01-02"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-12-03 27 → 2027-01-02 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `2312c6cee462` · [字段定义](../../DATASET.md)*
