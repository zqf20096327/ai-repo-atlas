# NVIDIA/cosmos

⭐ 12,636 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/NVIDIA/cosmos) · [官网](https://www.nvidia.com/en-us/ai/cosmos/) · 组织维护

**面向 Physical AI 开发者的世界模型与数据平台**

NVIDIA Cosmos 是构建物理 AI 应用的开放平台，覆盖机器人、自动驾驶、智能基础设施、制造、医疗、农业等行业。当前模型族 Cosmos 3 为基于统一 Mixture-of-Transformers 架构的 omnimodal 世界模型，分 Reasoner（文本/视觉输入→文本）与 Generator（多模态输入→视觉/音频/动作）两类，提供 Super/Nano/Edge 三档规模。仓库提供 cookbook 形式的 agent 可运行配方、快速上手示例，以及配套的训练、数据整理与评估工具（Cosmos Framework/Curator/Evaluator）。需先申请 Guardrail 门控仓库访问权，首跑下载 16B checkpoint，扩散步骤计算量大。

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

- Cosmos 3 三个基础模型：Super 64B、Nano 16B、Edge 4B，按部署层级划分
- Reasoner 与 Generator 双塔：世界理解/规划与模拟/预测/合成数据生成
- 配套 Cosmos Framework（SFT/LoRA/RL/蒸馏）、Curator、Evaluator 平台组件
- 默认开启 guardrail；发布 FP8 静态 checkpoint 与后训练示例 checkpoint

## 适用场景

- 生成合成驾驶数据并构建自动驾驶仿真
- 运行机器人策略的实时视觉推理与闭环仿真
- 在自有数据上做 SFT/LoRA/蒸馏后训练
- 通过 OpenAI 兼容 API 部署世界模型推理服务

## 场景标签

`多模态` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L37: NVIDIA Cosmos is an open platform for building physical AI applications, supporting industry verticals such as robo
> L39: **Cosmos 3**, the current model family, is a suite of omnimodal world models built on a unified Mixture-of-Transfor
> L50: The recipes are supported by the Cosmos platform, including Cosmos Framework for training infra (SFT, LoRA, RL, dis

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/cosmos 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 12378 --> 12659
    line [12401, 12413, 12424, 12429, 12432, 12440, 12463, 12473, 12483, 12484, 12491, 12500, 12520, 12532, 12531, 12537, 12547, 12562, 12582, 12591, 12598, 12607, 12611, 12616, 12619, 12636]
```

2026-11-19 12,401 → 2026-12-18 12,636（+235）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e3b54664438c` · [字段定义](../../DATASET.md)*
