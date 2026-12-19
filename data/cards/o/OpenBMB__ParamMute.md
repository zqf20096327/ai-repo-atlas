# OpenBMB/ParamMute

⭐ 64 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/OpenBMB/ParamMute) · [官网](https://passionate11.github.io/ParamMute-project-page/) · 组织维护 · 中文 README

**抑制参数记忆 FFN，让 RAG 更忠于检索证据的方法与评测基准**

NeurIPS 2025 论文配套代码：ParamMute 通过可视化定位与不忠实生成相关的中深层 FFN（UA-FFNs），推理时抑制其激活，并结合知识增强适配训练（SFT 或 input_contrastive 偏好优化）引导模型遵循上下文；附带 CoFaithfulQA 基准（6 个子集、8,529 条自然知识冲突样本）与 ConR/MemR/MR 指标。使用时需安装仓库内修改版 transformers，发布 LLaMA3-8B 系列模型与数据集于 Hugging Face。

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

- 定位并抑制与不忠实生成相关的 UA-FFN 层（LLaMA3-8B-Instruct 为 19–26 层）
- CoFaithfulQA 基准：真实未篡改证据与错误参数记忆的自然知识冲突评测（8,529 条）
- 推理时可动态调整抑制系数以控制对参数知识的依赖
- 发布 ParamMute-8B-SFT / KTO 模型与 Hugging Face 交互式 Space

## 适用场景

- 评测我的 RAG 系统在检索证据与模型记忆冲突时的忠实度
- 微调 LLaMA 类模型使其更遵循上下文证据
- 分析模型忽略检索内容时哪些 FFN 层被过度激活

## 场景标签

`模型评测` `RAG` `微调` · 领域:评测与运维

## 证据(README 行号)

> L62: **ParamMute** (NeurIPS 2025) makes retrieval-augmented LLMs more faithful to retrieved evidence by suppressing the 
> L66: We investigate the internal mechanisms behind unfaithful generation and identify a subset of **mid-to-deep (70%–90%
> L92: The testing data can be downloaded from CoFaithfulQA. (The dataset was previously released on Hugging Face as `chen

## 星数曲线

```mermaid
xychart-beta
    title "OpenBMB/ParamMute 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 63 --> 65
    line [64, 64]
```

2026-11-20 64 → 2026-12-19 64（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5bf4f853014e` · [字段定义](../../DATASET.md)*
