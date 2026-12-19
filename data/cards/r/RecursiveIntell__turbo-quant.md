# RecursiveIntell/turbo-quant

⭐ 28 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/RecursiveIntell/turbo-quant) · 个人维护

**为检索/向量系统提供 TurboQuant 压缩 sidecar 的 Rust 库**

实现 PolarQuant、TurboQuant、QJL 等向量化编解码原语（ICLR 2026 论文对应）的实验性 Rust crate：在保留原始精确向量的前提下生成压缩派生表示，用于近似候选生成与 KV-cache 阴影实验，强制要求精确重排后才可采纳候选，并输出带字节计数的 receipt 元数据。面向做向量检索/内存系统的开发者，README 明确不提供通用质量保证，需本地按 workload 基准测试。通过 crates.io 安装，构建时需 C 编译器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PolarQuant/TurboQuant/QJL 三类量化器与打包 wire 格式
- 强制 exact rerank 流程并生成 SearchReceiptV1 证据元数据
- KV-cache shadow 模式用于测量而非直接替换
- 线格式校验：头、维度、位宽、种子、有限值验证

## 适用场景

- 为向量检索系统降低候选生成阶段的存储与计算成本
- 对 KV-cache 压缩策略做可复现的基准测量
- 需要确定性、可审计压缩管线的研究实验

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: Experimental Rust codecs for derived vector-compression sidecars: PolarQuant, TurboQuant, QJL sketches, packed wire 
> L9: Exact vectors remain canonical while turbo-quant builds a compressed sidecar, generates approximate candidates, and 
> L121: `turbo-quant` is a reusable sidecar primitive. Integrations with a memory or retrieval system must define their ow

## 星数曲线

```mermaid
xychart-beta
    title "RecursiveIntell/turbo-quant 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-20 28 → 2026-12-19 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2fb8e9779b0d` · [字段定义](../../DATASET.md)*
