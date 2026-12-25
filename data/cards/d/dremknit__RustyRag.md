# dremknit/RustyRag

⭐ 10 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/dremknit/RustyRag) · [官网](https://www.npmjs.com/package/rustyrag-wasm) · 个人维护

**给浏览器端应用提供 32KB WASM 向量检索的 RAG 索引库**

以 Rust 编译为 WebAssembly 的向量索引库，面向无法或不应调用后端的场景提供纯客户端语义检索：向量压缩后用 SIMD 扫描并精排，面向 1k–100k 条 384–1536 维嵌入，查询亚毫秒级、索引比 f32 小 3.5–56×，零依赖、无服务器。仅索引向量，嵌入模型由用户自备（示例用 Transformers.js），文档 ID 映射需自行实现。npm 安装即用，也可从 Rust 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 32 KB WASM 二进制，零依赖，纯浏览器端运行，无需服务器
- 压缩向量 + SIMD 扫描 + 精排的三段式检索机制
- 索引可序列化为 Uint8Array，经 IndexedDB/OPFS 快速恢复
- 提供 bq+sq8/pq4 等多种压缩模式，按召回/延迟/体积取舍

## 适用场景

- 给文档站或博客加离线语义搜索
- 数据留在本地的笔记应用与浏览器扩展搜索
- 与浏览器内 LLM 组成 local-first RAG
- Node 脚本/CLI 中替代数据库的小型向量索引

## 场景标签

`语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L7: **Semantic search that runs entirely in the browser.** RustyRag is a 32 KB WebAssembly vector index for client-side 
> L16: It is built for **1k–100k embeddings** (384–1536 dims). Instead of walking a graph over raw floats, it **compresses

## 星数曲线

```mermaid
xychart-beta
    title "dremknit/RustyRag 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-23 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `7ddc11bcec16` · [字段定义](../../DATASET.md)*
