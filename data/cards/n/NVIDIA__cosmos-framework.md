# NVIDIA/cosmos-framework

⭐ 709 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/NVIDIA/cosmos-framework) · [官网](https://nvidia.github.io/cosmos-framework/) · 组织维护

**面向 Physical AI 开发者的世界模型训练与服务框架**

Cosmos-Framework 是训练与部署世界模型（含 Cosmos3 模型家族）的端到端框架：训练侧提供 FSDP/TP/CP/PP 分布式训练、DCP 检查点与 JSONL/WebDataset/LeRobot 数据适配器；推理侧支持 Diffusers/Transformers/vLLM 后端；服务侧可通过 NGC 上的 NIM 容器部署或按 NIM Recipe 自建容器；另含策略服务管线与 SFT/DPO/GRPO/PPO 等后训练与强化学习模块。安装依赖 uv 与指定 CUDA 版本，训练示例按 8×H100 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分布式训练（FSDP/TP/CP/PP）与 JSONL/WebDataset/LeRobot 数据集适配
- Diffusers/Transformers/vLLM 三种推理后端及 Ray+Gradio 在线服务
- NIM 容器部署路径，含 FP8/NVFP4、投机解码等预配置优化
- posttrain 模块覆盖 SFT/DPO/GRPO/PPO/蒸馏/扩散 RL 等算法

## 适用场景

- 微调或后训练 Cosmos3 等世界模型用于机器人策略
- 将模型以 NIM 容器部署为标准 API 服务
- 在自己采集的领域数据上做传感器/域适配训练

## 场景标签

`模型训练` `微调` `强化学习` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6:  Part of the NVIDIA Cosmos project family — the training and serving framework repository.
> L10: **Cosmos-Framework** is an end-to-end framework for training and serving world models, including the **Cosmos3** mo
> L13: - **Inference** — Diffusers / Transformers / vLLM backends with offline batch generation and online serving (Ray + 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/cosmos-framework 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 653 --> 714
    line [658, 660, 662, 666, 667, 669, 672, 676, 682, 683, 684, 685, 687, 691, 692, 694, 696, 698, 700, 701, 702, 704, 706, 709]
```

2026-11-24 658 → 2026-12-23 709（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f90d3b65e3e5` · [字段定义](../../DATASET.md)*
