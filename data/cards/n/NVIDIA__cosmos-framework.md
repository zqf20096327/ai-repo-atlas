# NVIDIA/cosmos-framework

⭐ 691 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/NVIDIA/cosmos-framework) · [官网](https://nvidia.github.io/cosmos-framework/) · 组织维护

**NVIDIA Cosmos 世界模型的训练与推理服务框架**

面向 Cosmos3 模型家族的端到端 Python 框架，统一在 cosmos_framework/ 包内提供四类能力：分布式训练（FSDP/TP/CP/PP、DCP 检查点、JSONL/WebDataset/LeRobot 数据适配器）、推理（Diffusers/Transformers/vLLM 后端，支持离线批量生成与 Ray+Gradio 在线服务）、策略服务（server-client 部署 Cosmos3 策略）以及后训练与强化学习（SFT/DPO/GRPO/PPO/蒸馏等算法运行时）。示例配方为 8 GPU（8×H100 80GB）配置，通过 uv 安装并区分 CUDA 12.8/13.0 依赖组。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 训练、推理、策略服务、后训练/RL 四合一的单一 Python 包
- Diffusers / Transformers / vLLM 三种推理后端，含 Ray+Gradio 在线服务
- DPO/GRPO/PPO/OPD/DiffusionNFT/SFT 后训练算法支持矩阵
- 内置 Agent Skills 与 AGENTS.md，供编码 agent 自动加载任务指令

## 适用场景

- 微调 Cosmos3-Nano 的 Transfer-Auto / Sim-Auto 检查点以适配自有数据
- 多 GPU 分布式训练世界模型并做混合精度与断点续训
- 部署 Cosmos3 策略的 server-client 推理服务
- 用离线/在线推理脚本从训练检查点生成视频等多模态输出

## 场景标签

`多模态` `微调` `推理引擎` `强化学习` · 领域:感知与多模态

## 证据(README 行号)

> L10: **Cosmos-Framework** is an end-to-end framework for training and serving world models, including the **Cosmos3** mo
> L13: - **Inference** — Diffusers / Transformers / vLLM backends with offline batch generation and online serving (Ray + 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/cosmos-framework 星数(近 22 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 632 --> 696
    line [637, 640, 642, 644, 645, 649, 656, 658, 660, 662, 666, 667, 669, 672, 676, 682, 683, 684, 685, 687, 691, 691]
```

2026-11-12 637 → 2026-12-11 691（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a1b100d30a8c` · [字段定义](../../DATASET.md)*
