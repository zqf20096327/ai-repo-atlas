# Gunesmonica86/milvus

⭐ 581 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Gunesmonica86/milvus) · [官网](https://gunesmonica86.github.io/milvus/) · 组织维护

**为 ML 工程师提供 Windows 上的开源向量数据库，存储嵌入做相似度检索**

Milvus 的 Windows 10/11 参考页面与分发入口，本体是开源向量数据库：通过 collection/显式 schema 存储嵌入向量，支持 HNSW 等索引类型、带过滤表达式的 search/query、upsert 写入与 num_entities 校验，可导出 Parquet 或快照。面向构建文档检索、推荐与 RAG 后端的机器学习工程师，用户文档以访谈形式呈现典型工作流，并提示 Windows 行为与官方版本可能存在差异。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 存储与索引嵌入向量，支持带过滤表达式的相似度检索
- 支持显式 schema 定义（维度、主键、标量字段）与 HNSW 索引
- 提供 docker compose 方式在 Windows 上启动服务并复现查询

## 适用场景

- 为 RAG 流水线搭建向量检索后端
- 做图像相似度检索演示
- 构建文档搜索与推荐系统的向量存储层

## 场景标签

`向量数据库` `推荐系统` · 领域:知识与检索

## 证据(README 行号)

> L1: Milvus - Open Source Vector Database on Windows 10/11
> L19: A machine learning engineer who builds retrieval systems for document search and recommendation. They have run Milv
> L59: Milvus is an open source project maintained by Zilliz and a broad contributor community. Windows behavior and clien

## 星数曲线

```mermaid
xychart-beta
    title "Gunesmonica86/milvus 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 634
    line [44, 186, 267, 373, 432, 502, 574, 581, 581]
```

2026-12-24 44 → 2027-01-02 581（+537）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `19edad2efca0` · [字段定义](../../DATASET.md)*
