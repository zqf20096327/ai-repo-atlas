# ahb-sjsu/turboquant-pro

⭐ 28 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/ahb-sjsu/turboquant-pro) · 个人维护

**面向嵌入索引与 LLM KV 缓存的按消费方度量压缩库**

提供嵌入索引与 LLM KV 缓存的量化压缩工具：PCA-Matryoshka 截断、频谱位宽分配、残差编码 IVF、非对称 K/V 量化（per-channel keys + PolarQuant values），并配套压缩域搜索、大于内存的分片/内存映射索引、rank 证书与漂移监控。核心原则是按下游消费方实际使用的度量（recall、perplexity、rank 证书）而非重建余弦来压缩与验收。以 PyPI 包提供，含 tqp CLI、vLLM KV connector、agent 工具接口；connectors/ 下的 API 在 2.0.0 前可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按消费方度量压缩：recall/perplexity/rank 证书，而非重建余弦
- PCA-Matryoshka + 频谱位宽分配 + 残差编码 IVF 索引
- 非对称 KV 缓存量化：per-channel keys + PolarQuant values，支持从模型名自动配置
- CLAIMS.md 可重放声明与 tqp certify/verify 证书工具链

## 适用场景

- 压缩向量库索引后直接在压缩码上做检索
- 为 LLM 推理压缩 KV 缓存并控制 perplexity 回退
- 对压缩部署生成可第三方复验的 rank 证书
- 管理超出内存规模的分片索引

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L10: **Consumer-aware compression for embedding indexes and LLM KV caches.** TurboQuant Pro compresses each vector by th
> L82: |Integrate (pgvector, FAISS, NATS, vLLM, …)|Integrations|

## 星数曲线

```mermaid
xychart-beta
    title "ahb-sjsu/turboquant-pro 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-19"]
    y-axis "stars" 26 --> 29
    line [27, 28, 27, 28, 28]
```

2026-11-20 27 → 2026-12-19 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d837b8adf9e9` · [字段定义](../../DATASET.md)*
