# NVIDIA/cosmos

⭐ 12,582 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/NVIDIA/cosmos) · [官网](https://www.nvidia.com/en-us/ai/cosmos/) · 组织维护

**物理 AI 开发者的世界模型平台：生成、推理、仿真与策略**

NVIDIA Cosmos 是一个面向物理 AI 的开放平台，包含 Cosmos 3 全模态世界模型家族（Reasoner 与 Generator 两个塔）、配套数据集与工具，面向机器人、自动驾驶、智能基础设施等行业的开发者。模型基于统一 Mixture-of-Transformers 架构，提供 64B/16B/4B 三档部署规格，支持视频生成、世界仿真、合成数据与策略学习。配套 Cosmos Framework（SFT/LoRA/RL/蒸馏训练）、Cosmos Curator（数据治理）与 Cosmos Evaluator（输出评估），通过 diffusers pipeline 与多种 serving 后端运行。需向 Hugging Face gated 仓库申请访问权限。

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

- Cosmos 3 全模态世界模型家族，Reasoner（理解/规划）与 Generator（生成/仿真）双塔
- 三档基础模型：Super 64B、Nano 16B、Edge 4B，覆盖数据中心到 Jetson 边缘部署
- 平台组件：Cosmos Framework 训练、Curator 数据治理、Evaluator 自动评估
- 发布 FP8 静态检查点及驾驶仿真、机器人策略等后训练示例检查点

## 适用场景

- 为机器人生成合成训练数据与闭环策略仿真
- 自动驾驶多视角视频与 LiDAR 场景生成
- 在后训练中让模型适配特定行业任务
- 在边缘设备上运行实时机器人策略与视觉推理

## 场景标签

`视频生成` `微调` `多模态` · 领域:内容生成

## 证据(README 行号)

> L37: NVIDIA Cosmos is an open platform for building physical AI applications, supporting industry verticals such as robo
> L39: **Cosmos 3**, the current model family, is a suite of omnimodal world models built on a unified Mixture-of-Transfor
> L92: |Cosmos3-Super|64B|H200 / B200 / GB200|Highest quality; synthetic data generation; teacher for distillation|

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/cosmos 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 12336 --> 12604
    line [12358, 12361, 12366, 12369, 12382, 12387, 12401, 12413, 12424, 12429, 12432, 12440, 12463, 12473, 12483, 12484, 12491, 12500, 12520, 12532, 12531, 12537, 12547, 12562, 12582, 12582]
```

2026-11-12 12,358 → 2026-12-11 12,582（+224）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `654149411c9c` · [字段定义](../../DATASET.md)*
