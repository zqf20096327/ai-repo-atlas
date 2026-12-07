# rryam/VecturaKit

⭐ 329 · Swift · MIT · 推送 2026-12-06 · [GitHub](https://github.com/rryam/VecturaKit) · 个人维护

**为端上 RAG 应用提供的 Swift 本地向量数据库**

Swift 编写的向量数据库框架，提供本地向量存储、索引与混合检索（向量相似度结合 BM25 文本搜索），面向 iOS/macOS 等苹果平台的端上应用。嵌入提供者采用可插拔协议设计：支持 Apple NaturalLanguage 框架（零外部依赖）、OpenAI 兼容 /v1/embeddings 端点、swift-embeddings 模型（独立包 VecturaEmbeddingsKit）与 MLX GPU 加速（独立包 VecturaMLXKit）。附带两个 CLI 工具；支持批量索引、持久化、自定义存储后端与搜索算法、以及面向 10 万级以上文档的内存管理策略。要求 Swift 6.0+ 与 macOS 15.0+/iOS 18.0+ 等较新系统版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可插拔嵌入提供者：NLContextualEmbedder / OpenAICompatibleEmbedder / SwiftEmbedder / MLXEmbedder
- 混合检索：向量相似度结合 BM25 文本搜索，搜索算法可通过协议自定义
- 支持自定义存储后端（SQLite、Core Data、云存储）与自定义存储位置
- 内存管理策略（自动/全内存/索引）覆盖数千到数百万文档规模

## 适用场景

- 在 iOS/macOS 应用中本地存储并检索文档向量
- 为端上 RAG 流程提供嵌入与混合检索层
- 通过 CLI 在本地测试 NaturalLanguage 或 OpenAI 兼容嵌入的检索效果

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: VecturaKit is a Swift-based vector database designed for on-device apps through local vector storage and retrieval.
> L5: Inspired by Dripfarm's SVDB, **VecturaKit** provides local vector storage, indexing, and hybrid search with pluggabl
> L26: - **Hybrid Search:** Combines vector similarity with BM25 text search for relevant search results (`VecturaKit`).

## 星数曲线

```mermaid
xychart-beta
    title "rryam/VecturaKit 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-20", "2026-12-02", "2026-12-07"]
    y-axis "stars" 324 --> 330
    line [325, 327, 328, 329, 328, 329, 329]
```

2026-11-07 325 → 2026-12-07 329（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7de13240590d` · [字段定义](../../DATASET.md)*
