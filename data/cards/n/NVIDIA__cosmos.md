# NVIDIA/cosmos

⭐ 12,562 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/NVIDIA/cosmos) · [官网](https://www.nvidia.com/en-us/ai/cosmos/) · 组织维护

**为机器人/自动驾驶等 Physical AI 开发者提供世界模型、数据与工具的平台**

NVIDIA Cosmos 是面向 Physical AI 应用构建的开源平台，覆盖机器人、自动驾驶、智能基础设施、制造等行业。当前模型族 Cosmos 3 为基于 Mixture-of-Transformers 的全模态世界模型，分 Reasoner（文本输出）与 Generator（视觉/音频/动作输出）两塔，提供 Super 64B / Nano 16B / Edge 4B 三档基模型及 FP8 静态检查点。仓库内含 cookbook 配方，配套 Cosmos Framework（SFT/LoRA/RL/蒸馏）、Curator 数据策展与 Evaluator 评估。首次运行需向 Hugging Face 门控仓库申请访问权限，扩散推理计算量大。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Reasoner/Generator 双塔全模态世界模型，输出视觉、音频与动作
- Super/Nano/Edge 三档基模型，覆盖 H200/B200 到 Jetson 边缘部署
- 配套训练（SFT/LoRA/RL/蒸馏）、数据策展与评估工具链
- 多种推理后端：Diffusers、vLLM、vLLM-Omni、SGLang、TensorRT-LLM、NIM

## 适用场景

- 为机器人策略学习生成合成数据与仿真环境
- 自动驾驶多视角视频与 LiDAR 场景生成
- 对自有数据做 SFT/LoRA/蒸馏后训练
- 通过 OpenAI 兼容 API 部署世界模型推理服务

## 场景标签

`微调` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L37: NVIDIA Cosmos is an open platform for building physical AI applications, supporting industry verticals such as robo
> L39: **Cosmos 3**, the current model family, is a suite of omnimodal world models built on a unified Mixture-of-Transfor
> L46: |**Generator**|text, vision, audio, action|vision, audio, action|world simulation, future prediction, synthetic dat

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/cosmos 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 12088 --> 12588
    line [12129, 12318, 12343, 12358, 12361, 12366, 12369, 12382, 12387, 12401, 12413, 12424, 12429, 12432, 12440, 12463, 12473, 12483, 12484, 12491, 12500, 12520, 12532, 12531, 12537, 12547, 12547]
```

2026-11-07 12,129 → 2026-12-08 12,547（+418）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `151f7ccfa7ea` · [字段定义](../../DATASET.md)*
