# CosmosYi/ReasoningShield

⭐ 61 · HTML · Apache-2.0 · 推送 2026-11-18 · [GitHub](https://github.com/CosmosYi/ReasoningShield) · [官网](https://cosmosyi.github.io/ReasoningShield/) · 组织维护

**检测大推理模型思维链安全风险的审核模型与数据集**

针对大推理模型（LRM）中间推理步骤可能含不安全内容的问题，提供基于 10 风险类别、3 安全级别分类体系训练的 1B/3B 审核模型，读取 query 与推理轨迹后输出风险分析（analysis 列）与判定（judgment 列，0/0.5/1），并计算 Accuracy/Precision/Recall/F1。配套 9.2K 对基准数据集（7K 训练 + 2.2K 人工标注测试）。提供 Transformers 与 vLLM 两套推理脚本，面向 AI 安全研究者与内容审核开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 1B/3B 两个审核模型（Hugging Face 托管，Apache 2.0）
- 9.2K 对 CoT 审核数据集：7K 训练（SFT+DPO）+ 2.2K 人工标注测试
- 10 风险类别、3 安全级别分类体系，含'潜在有害'中间档
- Transformers 与 vLLM 两种推理路径，输出逐步风险分析

## 适用场景

- 对大推理模型的思维链轨迹做安全审核与风险分级
- 在 CoT 审核基准上评测与复现论文结果
- 构建包含'潜在有害'细粒度标签的审核训练数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L43: Large Reasoning Models (LRMs) may include unsafe content in intermediate reasoning steps even when their final answ
> L47: - **1B and 3B** moderation models trained with structured risk analysis and contrastive learning.
> L112: The output CSV retains the input columns and adds `<model_name>_analysis` and `<model_name>_judgment`. The metrics

## 星数曲线

```mermaid
xychart-beta
    title "CosmosYi/ReasoningShield 星数(近 3 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-12-01"]
    y-axis "stars" 24 --> 64
    line [27, 61, 61]
```

2026-10-29 27 → 2026-12-01 61（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `01c0ba9023a0` · [字段定义](../../DATASET.md)*
