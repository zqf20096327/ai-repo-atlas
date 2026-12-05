# Tencent-Hunyuan/HiLS-Attention

⭐ 155 · Python · 推送 2026-12-04 · [GitHub](https://github.com/Tencent-Hunyuan/HiLS-Attention) · 组织维护 · 中文 README

**面向长上下文建模的分层稀疏注意力官方论文代码**

论文《Hierarchical Sparse Attention Done Right》的官方实现：HiLS-Attention 是一种块级稀疏注意力机制，用压缩的 chunk key 估计块质量替代量，并将注意力分解为块间与块内 softmax，在下一词预测损失下端到端学习块选择，用于高效长上下文训练。提供训练/续训脚本（345M 与 OLMo3 7B）、DCP 到 HF 的权重转换、PPL/RULER/LongBench/OpenCompass 评测脚本，以及 SGLang 原生推理后端（OpenAI 兼容 API）。面向模型研究与训练方向的使用者；README 注明块级稀疏在长程能力上略逊于 token 级 DSA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 块级稀疏注意力在语言建模损失下端到端学习块选择
- 支持从头预训练与续训脚本，含 landmark-token 调优
- 提供 PPL、RULER、LongBench v1、OpenCompass 评测脚本
- SGLang 原生 serving 后端，支持 OpenAI 兼容 API

## 适用场景

- 复现论文中 HiLS-Attention 的训练与评测
- 对自有语料做长上下文续训实验
- 通过 SGLang 以 OpenAI 兼容 API 部署长上下文模型服务

## 场景标签

`模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Official code for the paper Hierarchical Sparse Attention Done Right: Toward Infinite Context Modeling.
> L9: HiLS-Attention is a chunk-wise sparse attention mechanism that learns chunk selection end-to-end under the language-
> L194: HiLS-Attention has a native SGLang serving

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/HiLS-Attention 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-27", "2026-11-30", "2026-12-05"]
    y-axis "stars" 151 --> 156
    line [153, 152, 153, 154, 155, 155]
```

2026-11-02 153 → 2026-12-05 155（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9cf92d53075f` · [字段定义](../../DATASET.md)*
