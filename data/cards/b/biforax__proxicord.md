# biforax/proxicord

⭐ 16 · Rust · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/biforax/proxicord) · [官网](https://proxicord.biforax.com) · 组织维护

**面向开发者的 CPU 端向量检索引擎：无 GPU 做高召回语义搜索**

以 Rust 为核心的 CPU-first 近似最近邻（ANN）与语义向量检索引擎，编译为原生二进制、C ABI 共享库（7 符号冻结接口）及 Python/Node.js 预构建绑定，各语言走同一 SIMD 调度路径。检索管线为 IVF-PQ8 + OPQ 旋转、动态 F16/INT8 量化、预测路由与精确重排，带 12 项校验的防篡改索引加载（SHA-256/HMAC 密封）。内置 OpenAI 兼容 embeddings 客户端，也可用自备向量。安装途径为 cargo/pip/npm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多阶段检索管线：IVF-PQ8 + OPQ、动态量化、预测路由、精确重排
- 运行时 ISA 检测分发 AVX-512/AVX2/SSE4.2/NEON/标量内核
- 同一 Rust 核心提供 crates.io、PyPI、npm 与 C ABI 四种接入方式
- 10 阶段可复现基准管线，自动获取 SIFT-1M/DBpedia 数据集

## 适用场景

- 在无 GPU 的服务器或消费级硬件上部署向量检索服务
- 为 RAG 应用提供本地向量索引与文本搜索
- 需要校验过的生产索引加载（哈希/HMAC 密封）的场景
- 对 FAISS/Milvus/Qdrant 等引擎做同机基准对比

## 场景标签

`向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L20: Proxicord is a CPU-first approximate nearest-neighbor (ANN) and semantic vector retrieval engine engineered for hig
> L32: |**Built-In Embeddings**|OpenAI-compatible `/v1/embeddings` client (`Embedder` / `configure_embedding` / `search_te
> L163: |**Proxicord**|**`nprobe=96 rerank=2000 spill=2`**|**`0.9983`**|**`0.9921`**|**`13,599`**|**`1.87`**|**`206`**|

## 星数曲线

```mermaid
xychart-beta
    title "biforax/proxicord 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-23"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-03 15 → 2026-12-23 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `97af719e24a9` · [字段定义](../../DATASET.md)*
