# baidu-baige/LoongForge

⭐ 1,166 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/baidu-baige/LoongForge) · [官网](https://baidu-baige.github.io/LoongForge/) · 组织维护 · 中文 README

**在 NVIDIA GPU 与昆仑 XPU 上训练 LLM/VLM/扩散/具身模型的框架**

百度智能云百舸团队开源的训练框架，基于 Megatron-LM 与 torch-native 双后端：Megatron 后端覆盖 LLM、VLM、扩散模型的大规模预训练、mid-training、SFT 与 LoRA，torch-native 后端用 DDP/ZeRO-1/FSDP/HSDP 训练具身模型（VLA/WAM）。内置 40+ 开源模型的配置与启动脚本、checkpoint 转换与数据预处理工具，提供统一数据加载（LeRobot 格式）与 LIBERO/RoboTwin 等仿真器的闭环及并行评测。前身源自 AIAK-Training-LLM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Megatron 与 torch-native 双后端架构，覆盖 LLM/VLM/扩散/具身模型
- 支持预训练、mid-training、SFT、LoRA 与 DDP/ZeRO-1/FSDP/HSDP 分布式策略
- LeRobot 格式统一数据加载与 ego2gripper 视频转训练数据管线
- LIBERO/CALVIN/SimplerEnv 等仿真器统一评测与并行加速评测

## 适用场景

- 在企业 GPU/XPU 集群上做 LLM 与 VLM 的预训练和 SFT
- 训练 Pi0.5、GR00T 等 VLA 具身模型并在仿真器中评测
- 将第一人称操作视频转成多形态机器人的 LeRobot 训练数据

## 场景标签

`模型训练` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L33: **LoongForge** is an open-source training framework developed by the Baidu AI Cloud Baige team, built to deliver fa
> L35: - **High Performance** — Built on Megatron-LM and torch-native backends, with deep optimizations for training speed
> L55: - **Megatron Backend** — For LLM, VLM, and diffusion models, extended with MoE parallelism, per-component heterogen

## 星数曲线

```mermaid
xychart-beta
    title "baidu-baige/LoongForge 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 973 --> 1183
    line [990, 1005, 1015, 1030, 1037, 1039, 1043, 1051, 1062, 1066, 1079, 1093, 1101, 1110, 1124, 1137, 1149, 1154, 1155, 1154, 1156, 1157, 1158, 1159, 1164, 1166, 1166]
```

2026-12-03 990 → 2027-01-01 1,166（+176）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8a348a7b9af8` · [字段定义](../../DATASET.md)*
