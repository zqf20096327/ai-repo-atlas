# ashishpatel26/VectorDB-Schema

⭐ 4 · Jupyter Notebook · 推送 2026-11-20 · [GitHub](https://github.com/ashishpatel26/VectorDB-Schema) · 个人维护

**面向多行业 RAG 的向量库 schema 蓝图与入库守门实践**

以 Python 手工实现的向量数据库 schema 与入库守门蓝图：同一管道针对 pgvector、Qdrant、Weaviate、Milvus、Chroma、LanceDB 六个向量库各建 8 个行业索引（共 48 个）。Word/PDF 经 LangChain 加载，依次通过来源、用途、分级、ACL、保留期、敏感信息扫描等 fail-closed 门禁，不合格文档进入隔离区；查询时租户/ACL/状态/有效期预过滤在库内完成。以 Jupyter notebook 形式提供，每个库运行相同的 14 节测试以便横向对比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- fail-closed 入库门禁：来源/用途/分级/ACL/保留期/敏感扫描，坏文档入隔离区
- 一套 Pydantic schema 作为唯一 schema 来源，派生 DDL、collection 配置与 JSON Schema
- 租户 + ACL + 状态 + 有效期过滤在数据库查询内完成，各库展示各自隔离机制
- 6 库 × 8 行业 = 48 个索引，每库 notebook 含相同的 14 节与断言，指标输出为 JSON 供对比

## 适用场景

- 为多租户 RAG 系统设计带 ACL 与生命周期的向量库 schema
- 在 pgvector/Qdrant/Weaviate/Milvus/Chroma/LanceDB 间对比租户隔离实现方式
- 参考 fail-closed 门禁拦截含密钥、SSN 或卡号的文档进入向量索引

## 场景标签

`RAG` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L37: This repo implements the **Vector Database Schema & Ingestion Guardrails** blueprint by hand, in Python, and runs t
> L41: - **One Pydantic schema** (base record + typed industry fields) is the only schema source. DDL, collection configs 

## 星数曲线

```mermaid
xychart-beta
    title "ashishpatel26/VectorDB-Schema 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `13bbe50d01e3` · [字段定义](../../DATASET.md)*
