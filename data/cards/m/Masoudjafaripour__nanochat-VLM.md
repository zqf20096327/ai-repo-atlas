# Masoudjafaripour/nanochat-VLM

⭐ 29 · Rust · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/Masoudjafaripour/nanochat-VLM) · [官网](https://masoudjafaripour.github.io/projects/nanochat-vlm/) · 个人维护

**面向学习者的低成本端到端视觉语言模型训练实现**

基于 Karpathy 的 nanochat 扩展出的多模态实现：Python 端按 tokenizer → GPT 解码器 → 视觉编码器 + 投影器 → 多模态训练的流水线训练 VLM；Rust 端提供预处理、数据加载、带 KV cache 的推理引擎、CLI、REST API 与 WASM 浏览器构建，输出与 PyTorch 对齐。定位为学习、研究与可改造性，明确不为规模化设计；VLM 各阶段仍在 notebooks 原型中，未提升到 src/ 训练脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Python 训练 + Rust 推理双栈，logits 误差约 1e-6
- BPE tokenizer 经 rustbpe 训练，可通过 tiktoken/HF tokenizers 快速推理
- 单 depth 参数控制模型规模，可跑 CPU 级或多 GPU 级
- 6 个分阶段 notebook 覆盖视觉 token 化到多模态生成

## 适用场景

- 在有限算力（单 GPU）上从头训练一个小型 VLM
- 逐组件学习视觉-语言融合的实现细节
- 用 Rust/Candle/WASM 部署多模态推理

## 场景标签

`多模态` `模型训练` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L10: **nanochat-VLM** brings nanochat to multimodality. It trains a small but complete **Vision-Language Model (VLM)** w
> L12: - **Train in Python:** tokenizer → language model → vision projector → multimodal training, as nanochat-style scrip
> L117: Python trains the model. `rust/` runs it fast on CPU, on a server, or in the browser: preprocessing, data loading,

## 星数曲线

```mermaid
xychart-beta
    title "Masoudjafaripour/nanochat-VLM 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-21 29 → 2026-12-20 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cdb596af9b71` · [字段定义](../../DATASET.md)*
