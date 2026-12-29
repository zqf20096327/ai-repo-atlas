# biforax/proxicord

⭐ 16 · Rust · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/biforax/proxicord) · [官网](https://proxicord.biforax.com) · 组织维护

**CPU 优先的 Rust 向量检索引擎：高召回低内存相似度搜索**

Rust 编写的 CPU 优先向量检索引擎，通过 IVF-PQ8 + OPQ 旋转、动态精度量化（F16/INT8）、预测路由与精确重排组成的多阶段检索管线，面向通用硬件做高召回、低内存相似度搜索。同一 Rust 核心发布为 crates.io、PyPI、npm 包与 7 符号 C ABI 库及 CLI，运行时按 ISA 检测分发 AVX-512/AVX2/SSE4.2/NEON/标量内核。提供 OpenAI 兼容 embeddings 客户端与 12 项校验的索引加载。README 注明其不含查询服务器、复制或存储引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多阶段检索管线：IVF-PQ8+OPQ、量化、预测路由、精确重排
- 运行时 SIMD 分发（AVX-512/AVX2/SSE4.2/NEON/标量）无需手动调优
- 一个核心发布到 crates.io/PyPI/npm/C ABI 四个生态
- 12 项校验的索引加载（SHA-256、可选 HMAC-SHA256 密封、机内召回验证）

## 适用场景

- 在无 GPU 的通用服务器上做向量相似度检索
- 为 RAG 系统提供本地向量检索组件
- 用内置基准管线在 SIFT-1M/DBpedia 等数据集上复现评测

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L20: Proxicord is an open-source, CPU-first vector retrieval engine written in Rust, designed for high recall and memory
> L32: |**Built-In Embeddings**|OpenAI-compatible `/v1/embeddings` client (`Embedder` / `configure_embedding` / `search_te
> L45: |Ecosystem|Package|Install Command|

## 星数曲线

```mermaid
xychart-beta
    title "biforax/proxicord 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-29"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-03 15 → 2026-12-29 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `098c9e6b2534` · [字段定义](../../DATASET.md)*
