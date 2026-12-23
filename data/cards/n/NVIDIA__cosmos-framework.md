# NVIDIA/cosmos-framework

⭐ 709 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/NVIDIA/cosmos-framework) · [官网](https://nvidia.github.io/cosmos-framework/) · 组织维护

**为开发者提供世界模型训练与推理部署的端到端框架**

Cosmos-Framework 是训练与服务（serving）世界模型的端到端框架，核心 Python 包为 cosmos_framework/，覆盖四大模块：基于 FSDP/TP/CP/PP 的分布式训练（含 DCP 检查点与 JSONL/WebDataset/LeRobot 数据集适配器）、Diffusers/Transformers/vLLM 推理后端（离线批量生成与 Ray+Gradio 在线服务）、策略服务器-客户端部署管线，以及 SFT/DPO/GRPO/PPO 等后训练与强化学习运行时。通过 uv 管理依赖，提供 NGC 容器镜像，README 面向需要训练/微调/部署 Cosmos3 模型族的工程师。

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

- 分布式训练：FSDP/TP/CP/PP 并行与 DCP 检查点、safetensors 导入导出
- 多后端推理：Diffusers/Transformers/vLLM，支持离线批量与在线服务
- 后训练与 RL：DPO/GRPO/PPO/OPD/DiffusionNFT/SFT 算法与模型支持矩阵
- 内置 Agent Skills：为 Claude Code/Codex CLI 等编码代理提供 SKILL.md 任务指令

## 适用场景

- 在自己的数据上微调 Cosmos3-Nano 的 Transfer-Auto/Sim-Auto 检查点
- 单卡或多卡加载训练后的检查点做视频/多模态生成推理
- 通过策略服务器部署具身策略给机器人下游项目
- 用 DPO/GRPO 等算法对 Qwen、GR00T 等模型做后训练

## 场景标签

`微调` `模型训练` `推理引擎` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L10: **Cosmos-Framework** is an end-to-end framework for training and serving world models, including the **Cosmos3** mo
> L12: - **Training** — distributed FSDP / TP / CP / PP trainer, native DCP checkpoints with HuggingFace `safetensors` imp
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a31b258ec99e` · [字段定义](../../DATASET.md)*
