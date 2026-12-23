# ahb-sjsu/turboquant-pro

⭐ 28 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ahb-sjsu/turboquant-pro) · 组织维护

**面向嵌入索引与 LLM KV cache 的消费端感知压缩库**

TurboQuant Pro 提供 PCA-Matryoshka 与 TurboQuant 两类量化工具，按下游消费端实际使用的度量（召回率、attention/生成质量）来压缩嵌入索引与 KV cache，而非仅以重建 cosine 为准。核心机制包括压缩域直接检索、per-channel key + PolarQuant value 的非对称 K/V 量化、rank certificate 无分布假设认证、CLAIMS.md 可复现台账与 tqp replay/一键复现命令，并提供 vLLM connector 与 pgvector/FAISS/LangChain 等集成。以 PyPI 包与 tqp CLI 形式分发；2.0.0 尚为 pre-release，connectors/ 下 API 在 2.0.0 前可能变动，部分实测配置与发布实现不一致（#365、#372）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- consumer-aware 压缩：按消费端度量（recall/perplexity/rank certificate）验收而非重建 cosine
- KV cache 非对称量化：per-channel keys + PolarQuant values，并记录重建指标与困惑度背离的案例
- CLAIMS.md 台账 + tqp replay：每个头条数字带复现状态、数据集与硬件，CI 门控
- rank certificate / tqp certify / verify：无分布假设的排序下界与第三方复核

## 适用场景

- 压缩向量索引并在低字节预算下直接检索
- 为 LLM 推理压缩 KV cache 并保持生成质量
- 为向量库/LLM 部署生成排序证书并做第三方复核
- 从 agent（LangChain/DSPy/MCP）驱动压缩与认证流程

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L10: **Consumer-aware compression for embedding indexes and LLM KV caches.** TurboQuant Pro compresses each vector by th
> L23: - **At scale & in production:** compressed-domain search, persisted / **larger-than-RAM** sharded + memory-mapped i
> L90: |Integrate (pgvector, FAISS, NATS, vLLM, …)|Integrations|

## 星数曲线

```mermaid
xychart-beta
    title "ahb-sjsu/turboquant-pro 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-03", "2026-12-23"]
    y-axis "stars" 26 --> 29
    line [28, 27, 28, 28]
```

2026-11-24 28 → 2026-12-23 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6de24f3eb053` · [字段定义](../../DATASET.md)*
