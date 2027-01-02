# AbhishekLabs6585/supabase-vector

⭐ 570 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/AbhishekLabs6585/supabase-vector) · [官网](https://abhisheklabs6585.github.io/supabase-vector/) · 个人维护

**面向 AI 应用开发者的 Supabase/pgvector 向量检索参考工具包**

以 Windows 10/11 参考页形式组织的向量检索工具包，围绕 Supabase + Postgres pgvector 展开嵌入存储与相似度搜索。内容覆盖 match_documents RPC 调优、vector(1536) 嵌入列建表、HNSW/IVFFlat 索引选择、元数据过滤下推 SQL、混合检索，以及用小型评估集量化查询质量的工作流；并提供参考文档站点。面向为文档问答类产品构建检索功能的后端工程师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 pgvector 索引（HNSW/IVFFlat）、元数据过滤与混合查询
- 提供 match_documents RPC 的相似度查询与阈值调优参考
- 提供 GitHub Pages 参考文档站点
- 面向 RAG 场景的嵌入管道与查询工作流示例

## 适用场景

- 为文档问答产品搭建向量检索后端
- 在 Postgres 上选型 HNSW 或 IVFFlat 索引并调优召回
- 把查询与过滤逻辑封装为 Postgres RPC 供应用调用

## 场景标签

`RAG` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L20: A backend engineer building retrieval features for a document Q&A product, using Supabase Vector for about two year
> L60: Supabase Vector runs on Supabase and Postgres with the pgvector extension. Supabase, Postgres, and pgvector are tra

## 星数曲线

```mermaid
xychart-beta
    title "AbhishekLabs6585/supabase-vector 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 622
    line [42, 180, 259, 364, 437, 498, 562, 570, 570]
```

2026-12-24 42 → 2027-01-02 570（+528）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `4e1c1efc27df` · [字段定义](../../DATASET.md)*
