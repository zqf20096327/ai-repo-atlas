# NVIDIA/cosmos-framework

⭐ 701 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/NVIDIA/cosmos-framework) · [官网](https://nvidia.github.io/cosmos-framework/) · 组织维护

**面向 Physical AI 研究者的世界模型训练与推理框架**

NVIDIA 提供的端到端训练与推理框架，覆盖 Cosmos3 模型家族：分布式训练（FSDP/TP/CP/PP）、Diffusers/Transformers/vLLM 推理后端、策略服务（server-client）以及 SFT、DPO、GRPO、PPO、蒸馏等后训练与强化学习流程。数据侧支持 JSONL、WebDataset、LeRobot 适配器，检查点使用 DCP 与 HuggingFace safetensors 互通。示例配方按 8×H100 配置提供，安装依赖 uv 与指定 CUDA 版本组。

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

- 分布式训练器支持 FSDP/TP/CP/PP 与 DCP 检查点
- 推理支持 Diffusers/Transformers/vLLM 三种后端，含离线批量与 Ray+Gradio 在线服务
- 后训练模块提供 DPO/GRPO/PPO/OPD/DiffusionNFT/SFT 算法
- 为 Claude Code、Codex CLI、Cursor 等编码代理捆绑 SKILL.md 技能

## 适用场景

- 在自有数据上微调 Cosmos3-Nano 世界模型
- 部署 Cosmos3 策略的 server-client 服务
- 对具身策略做在线强化学习或蒸馏
- 让编码代理按 SKILL.md 执行推理/训练任务

## 场景标签

`微调` `推理引擎` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L10: **Cosmos-Framework** is an end-to-end framework for training and serving world models, including the **Cosmos3** mo
> L12: - **Training** — distributed FSDP / TP / CP / PP trainer, native DCP checkpoints with HuggingFace `safetensors` imp
> L15: - **Post-training and RL** — supervised, preference-based, reinforcement-learning, distillation, diffusion, and emb

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/cosmos-framework 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 640 --> 705
    line [645, 649, 656, 658, 660, 662, 666, 667, 669, 672, 676, 682, 683, 684, 685, 687, 691, 692, 694, 696, 698, 700]
```

2026-11-18 645 → 2026-12-17 700（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `49a552926a17` · [字段定义](../../DATASET.md)*
