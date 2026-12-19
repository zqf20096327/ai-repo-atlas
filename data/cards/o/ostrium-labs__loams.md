# ostrium-labs/loams

⭐ 39 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/ostrium-labs/loams) · [官网](https://loams.dev) · 组织维护

**自托管混合检索引擎：对象存储上的关键词+向量+图检索**

以 Rust 编写的自托管搜索引擎，在本地目录或自有对象存储的集合上组合关键词搜索、向量搜索、过滤与图扩展；底层用 Lance 做向量、Tantivy 做全文，通过倒数排序融合两类结果。提供原生 API 及 TypeScript/Python SDK，并内置 Elasticsearch 与 Qdrant 适配器覆盖其文档化 API 子集；写路径经共享日志保证一致性读。从源码 cargo 构建，另有 Compose 私有部署与桌面版预览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 关键词+向量混合检索，倒数排序融合结果
- 支持本地目录与自有对象存储作为集合后端
- 原生 API 加 TypeScript/Python SDK，另含 Elasticsearch 与 Qdrant 兼容适配器
- 图扩展 API 可从匹配文档探索关联关系

## 适用场景

- 在自有对象存储上搭建自托管的混合检索服务
- 用 Arrow Flight SQL 或 SDK 查询文档集合
- 从检索结果出发做图关系探索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: Loams is a self-hosted search engine written in Rust. It combines keyword search, vector search, filters, and graph 
> L9: - **Hybrid retrieval.** Collections use Lance and Tantivy for vectors and full-text search. A query can fuse keyword
> L12: - **Client APIs.** Use the native API and the TypeScript or Python SDK. The Elasticsearch and Qdrant adapters cover

## 星数曲线

```mermaid
xychart-beta
    title "ostrium-labs/loams 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-19"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-11-20 38 → 2026-12-19 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8ecb763a6fbf` · [字段定义](../../DATASET.md)*
