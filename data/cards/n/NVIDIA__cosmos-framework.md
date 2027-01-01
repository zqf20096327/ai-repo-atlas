# NVIDIA/cosmos-framework

⭐ 715 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/NVIDIA/cosmos-framework) · [官网](https://nvidia.github.io/cosmos-framework/) · 组织维护

**NVIDIA 世界模型训练与服务框架，供开发者训练部署 Cosmos3**

NVIDIA Cosmos 项目家族中的训练与服务框架仓库：以 cosmos_framework Python 包为核心，提供分布式 FSDP/TP/CP/PP 训练、DCP 检查点与 safetensors 导入导出、JSONL/WebDataset/LeRobot 数据集适配；推理支持 Diffusers/Transformers/vLLM 后端的离线批量生成与在线服务（Ray+Gradio）；可通过 NGC 上的 NVIDIA NIM 容器部署，或用开源 NIM Recipe 自建服务容器；另含策略服务的 server-client 流水线与后训练/RL 模块（DPO/GRPO/PPO 等算法），模型集成覆盖 Cosmos3、GR00T-N1.7、π0.5、Qwen 系列及 Hugging Face 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分布式训练：FSDP/TP/CP/PP 并行与 DCP 检查点、safetensors 导入导出
- 推理后端可选 Diffusers/Transformers/vLLM，支持离线批量与在线服务（Ray+Gradio）
- 可通过 NVIDIA NIM 容器部署，含 FP8/NVFP4、投机解码等预配置优化
- 后训练/RL 通用运行时：DPO/GRPO/PPO/OPD/扩散模型 RL 等算法

## 适用场景

- 训练或后训练（SFT/DPO/GRPO 等）Cosmos3 世界模型
- 微调 Transfer-Auto/Sim-Auto 检查点做域或传感器适配
- 将 Cosmos3 策略以 server-client 流水线部署给机器人使用
- 用 NIM 或自建容器提供模型推理 API 服务

## 场景标签

`微调` `强化学习` `推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L6:  Part of the NVIDIA Cosmos project family — the training and serving framework repository.
> L10: **Cosmos-Framework** is an end-to-end framework for training and serving world models, including the **Cosmos3** mo
> L13: - **Inference** — Diffusers / Transformers / vLLM backends with offline batch generation and online serving (Ray + 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/cosmos-framework 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 673 --> 718
    line [676, 682, 683, 684, 685, 687, 691, 692, 694, 696, 698, 700, 701, 702, 704, 706, 709, 710, 711, 715, 715]
```

2026-12-02 676 → 2027-01-01 715（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4f95effcfacf` · [字段定义](../../DATASET.md)*
