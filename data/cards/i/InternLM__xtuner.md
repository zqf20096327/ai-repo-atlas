# InternLM/xtuner

⭐ 5,223 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/InternLM/xtuner) · [官网](https://xtuner.readthedocs.io/zh-cn/latest/) · 组织维护 · 中文 README

**面向超大规模 MoE 模型的 LLM 训练引擎**

XTuner V1 是一个面向超大规模 MoE 模型的 LLM 训练引擎，针对预训练、指令微调与强化学习场景，采用区别于传统 3D 并行的 Dropless 训练策略。支持长序列训练、DeepSpeed Ulysses 序列并行，覆盖 Intern S1、InternVL、Qwen3、GPT OSS、DeepSeek V3、Kimi K2 等模型，支持 GPU 与 Ascend NPU。算法组件已实现多模态预训练、SFT 与 GRPO，推理侧集成 LMDeploy。以 PyPI 包发布，Apache 2.0 许可。README 未给出具体安装命令步骤。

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
- 64k 序列长度训练 200B MoE 模型，支持 DeepSpeed Ulysses 序列并行
- 支持多模态预训练、SFT 与 GRPO 强化学习算法
- 训练后端与 LMDeploy 等推理框架集成

## 适用场景

- 训练或微调大规模 MoE 语言模型
- 多模态视觉语言模型的预训练与指令微调
- 用 GRPO 等算法对大模型做强化学习对齐

## 场景标签

`模型训练` `微调` `强化学习` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L30: XTuner V1 is a next-generation LLM training engine specifically designed for ultra-large-scale MoE models. Unlike t
> L56: Our vision is to establish XTuner V1 as a versatile training backend that seamlessly integrates with the broader op
> L74: - ✅ **Multimodal Pre-training** - Full support for vision-language model training

## 星数曲线

```mermaid
xychart-beta
    title "InternLM/xtuner 星数(近 12 点)"
    x-axis ["2026-11-17", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 5221 --> 5225
    line [5223, 5224, 5223, 5224, 5222, 5223, 5222, 5223, 5224, 5222, 5223, 5223]
```

2026-11-17 5,223 → 2026-12-16 5,223（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `76015613230b` · [字段定义](../../DATASET.md)*
