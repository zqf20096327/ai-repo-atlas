# taladb/taladb

⭐ 101 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/taladb/taladb) · [官网](https://taladb.dev) · 个人维护

**为本地优先 AI 应用提供嵌入式文档与向量数据库**

TalaDB 是一个以 Rust 为核心的嵌入式数据库引擎，在同一进程内存储 JSON 文档与其向量嵌入，支持 MongoDB 风格过滤、二级索引、精确 k-NN 与可选 HNSW 向量搜索、BM25 全文搜索及混合检索（RRF 融合）。数据写入具备 ACID 事务与可选 AES-GCM-256 加密，提供加密备份恢复、实时查询、迁移与变更 webhook（不做复制）。通过 WebAssembly/napi-rs/JSI/JNI/C FFI 绑定，同一引擎覆盖浏览器、Node.js、React Native、Android、iOS、macOS 与 Rust。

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

- 文档与向量在同一嵌入式引擎内存储，无服务器、无云端往返
- 向量搜索（cosine/dot/euclidean、可选 HNSW）与 BM25 全文、RRF 混合检索
- ACID 事务、可选 AES-GCM-256 静态加密与跨端加密备份恢复
- 一套 API 覆盖浏览器/Node.js/React Native/Android/iOS/macOS/Rust 六类平台

## 适用场景

- 为离线或本地优先应用内嵌文档与向量检索能力
- 在移动端（Android/iOS）应用内实现语义搜索
- 混合检索：关键词与向量排序融合的本地搜索

## 场景标签

`语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L8:  An embedded document and vector database with a Rust core,
> L21: TalaDB stores JSON documents and their vector embeddings in one embedded engine. You
> L51: Each platform has a thin binding over the `taladb` crate: WebAssembly in the browser,

## 星数曲线

```mermaid
xychart-beta
    title "taladb/taladb 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 98 --> 122
    line [120, 117, 105, 106, 103, 104, 102, 101, 100, 101, 102, 101, 100, 101, 102, 102]
```

2026-12-03 120 → 2027-01-02 102（-18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `53bc7010da63` · [字段定义](../../DATASET.md)*
