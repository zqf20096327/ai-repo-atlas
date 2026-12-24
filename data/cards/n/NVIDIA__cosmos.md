# NVIDIA/cosmos

⭐ 12,695 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/NVIDIA/cosmos) · [官网](https://www.nvidia.com/en-us/ai/cosmos/) · 组织维护

**为物理 AI 开发者提供世界模型、数据集与工具的开放平台**

NVIDIA Cosmos 是面向物理 AI 应用的开放平台，覆盖机器人、自动驾驶、智能基础设施等行业。当前模型家族 Cosmos 3 基于 Mixture-of-Transformers 架构，含 Reasoner（世界理解与任务规划）与 Generator（世界模拟、未来预测、合成数据）两类。仓库提供 quickstart 示例、推理与后训练配方、Cookbook，以及训练框架 Cosmos Framework、数据策展 Cosmos Curator、评测系统 Cosmos Evaluator。模型按部署规模分 Super/Nano/Edge 三档，运行需 Hugging Face gated access，输出默认带 guardrails。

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

- Cosmos 3 双塔架构：Reasoner（文本理解/规划）与 Generator（视频/音频/动作生成）
- 三档基础模型：64B Super、16B Nano、4B Edge，覆盖数据中心到 Jetson 边缘部署
- 平台配套 Cosmos Framework（SFT/LoRA/RL/蒸馏）、Curator（数据策展）与 Evaluator（评测）
- 支持 vLLM、SGLang、TensorRT-LLM、NIM 等多种服务后端

## 适用场景

- 为机器人生成合成训练数据与闭环策略仿真
- 生成自动驾驶多视角仿真视频与场景迁移数据
- 后训练定制世界模型用于视觉推理与任务规划

## 场景标签

`模型评测` `微调` `视频生成` · 领域:评测与运维

## 证据(README 行号)

> L37: NVIDIA Cosmos is an open platform for building physical AI applications, supporting industry verticals such as robo
> L46: |**Generator**|text, vision, audio, action|vision, audio, action|world simulation, future prediction, synthetic dat
> L130: Cosmos 3 runs on Diffusers, Transformers, vLLM, vLLM-Omni, SGLang, TensorRT-LLM, and NIM. Pick a backend in the en

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/cosmos 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 12415 --> 12720
    line [12440, 12463, 12473, 12483, 12484, 12491, 12500, 12520, 12532, 12531, 12537, 12547, 12562, 12582, 12591, 12598, 12607, 12611, 12616, 12619, 12636, 12644, 12652, 12654, 12673, 12687, 12695]
```

2026-11-25 12,440 → 2026-12-24 12,695（+255）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `806d5d717089` · [字段定义](../../DATASET.md)*
