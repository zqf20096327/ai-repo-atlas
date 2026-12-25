# ahb-sjsu/turboquant-pro

⭐ 28 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ahb-sjsu/turboquant-pro) · 组织维护

**面向开发者的嵌入索引与 LLM KV 缓存压缩库**

PyPI 分发的 Python 库（含 tqp CLI），提供按下游消费者指标（召回率、困惑度、秩证书）进行的向量量化与 KV 缓存量化：PCA-Matryoshka 降维、ADC/IVF 索引、非对称 K/V 量化，支持超内存分片 mmap 索引、vLLM KV 连接器与 pgvector/FAISS 等集成，并附带 agent 工具接口。核心机制是 CLAIMS.md 声明账本加 CI 门控的一键 replay 复现，以及秩证书认证流程。README 同时披露多处结论的测量与发布配置差异及未覆盖的实验范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 按消费者实际使用的指标（recall/困惑度/秩证书）驱动压缩与验收
- 非对称 KV 量化：per-channel keys + PolarQuant values，附架构自适配 AutoConfig
- CLAIMS.md 声明账本 + tqp replay 一键复现，CI 门控发布数字
- 秩证书/认证工具链（tqp certify/verify/compose）与第三方可验证机制

## 适用场景

- 压缩大规模向量索引并在压缩域直接检索，控制内存与磁盘占用
- 为长上下文 LLM 推理压缩 KV 缓存，降低显存字节
- 对量化部署产出可第三方复验的秩证书与漂移监控
- 让 agent 通过 agent_tools/MCP 读取压缩工件的安全操作边界

## 场景标签

`向量数据库` `模型量化` · 领域:知识与检索

## 证据(README 行号)

> L10: **Consumer-aware compression for embedding indexes and LLM KV caches.** TurboQuant Pro compresses each vector by th
> L27: The latest **published** pre-release is **2.0.0a3** (scan kernel v3, bit widths that follow the spectrum, residual-
> L90: |Integrate (pgvector, FAISS, NATS, vLLM, …)|Integrations|

## 星数曲线

```mermaid
xychart-beta
    title "ahb-sjsu/turboquant-pro 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-25"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-26 27 → 2026-12-25 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2033f86bdcef` · [字段定义](../../DATASET.md)*
