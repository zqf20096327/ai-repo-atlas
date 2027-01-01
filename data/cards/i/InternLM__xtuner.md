# InternLM/xtuner

⭐ 5,228 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/InternLM/xtuner) · [官网](https://xtuner.readthedocs.io/zh-cn/latest/) · 组织维护 · 中文 README

**面向超大 MoE 模型的 LLM 训练引擎**

XTuner V1 是面向超大参数 MoE 模型的 LLM 训练引擎，覆盖预训练、指令微调与强化学习。机制上采用 Dropless 训练，避免传统 3D 并行中的大粒度专家并行；支持 DeepSpeed Ulysses 序列并行实现长序列训练，并针对 Ascend NPU 做专门优化。README 给出支持模型清单（Intern S1、InternVL、Qwen3 MoE、Deepseek V3 等）及与 LMDeploy 等推理引擎的集成路线图，但未给出具体安装步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Dropless 训练：200B 级 MoE 无需专家并行，600B 仅需节点内专家并行
- 支持最长 1T 参数 MoE 模型训练与 64k 序列长度
- 已实现多模态预训练/微调与 GRPO 强化学习算法
- 支持 Ascend A3 Supernode 与 NVIDIA H800 等 GPU/NPU 硬件

## 适用场景

- 对百亿到千亿参数的 MoE 模型做预训练或指令微调
- 训练视觉-语言多模态模型
- 用 GRPO 等算法对大模型做强化学习
- 在 Ascend NPU 集群上进行大规模训练

## 场景标签

`模型训练` `微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L30: XTuner V1 is a next-generation LLM training engine specifically designed for ultra-large-scale MoE models. Unlike t
> L52: XTuner V1 is committed to continuously improving training efficiency for pre-training, instruction fine-tuning, and
> L56: Our vision is to establish XTuner V1 as a versatile training backend that seamlessly integrates with the broader op

## 星数曲线

```mermaid
xychart-beta
    title "InternLM/xtuner 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 5221 --> 5231
    line [5223, 5222, 5223, 5224, 5222, 5223, 5224, 5225, 5224, 5225, 5228, 5229, 5230, 5228, 5228]
```

2026-12-03 5,223 → 2027-01-01 5,228（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5a4772536c8c` · [字段定义](../../DATASET.md)*
