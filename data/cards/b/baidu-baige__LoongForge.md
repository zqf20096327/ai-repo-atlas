# baidu-baige/LoongForge

⭐ 1,110 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/baidu-baige/LoongForge) · [官网](https://baidu-baige.github.io/LoongForge/) · 组织维护 · 中文 README

**训练 LLM/VLM/扩散与具身模型的框架，支持 NVIDIA GPU 与昆仑 XPU**

百度智能云千帆团队开源的训练框架，源自 AIAK-Training-LLM，采用多后端架构：Megatron 后端服务 LLM/VLM/扩散模型，torch-native 后端服务具身模型（VLA/WAM），后者基于 DDP/ZeRO-1/FSDP/HSDP。覆盖预训练、mid-training、SFT 与 LoRA，提供 40+ 模型的配置与启动脚本、checkpoint 转换和数据预处理工具，并集成 LIBERO/RoboTwin 等仿真环境的闭环与并行评估模块。Apache 2.0 许可，提供 Docker Hub 预构建镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双后端架构：Megatron 后端（LLM/VLM/扩散）与 torch-native 后端（具身模型）
- 支持预训练、mid-training、SFT、LoRA 与 FP8/INT4 训练，覆盖 40+ 开源模型
- 具身模型统一数据加载（LeRobot v2/v3）、训练与仿真评估（LIBERO/CALVIN/SimplerEnv 等）
- MoE 专家负载均衡（TAOT）与长序列 Context Parallel 优化

## 适用场景

- 在企业 GPU/XPU 集群上大规模预训练或微调 LLM/VLM
- 训练和评估 Pi0.5、GR00T 等机器人 VLA 策略模型
- 训练扩散模型并复现官方对齐的训练损失曲线
- 将训练好的策略导出为 PhyAI bundle 用于推理服务

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L33: **LoongForge** is an open-source training framework developed by the Baidu AI Cloud Baige team, built to deliver fa
> L51: Since optimal training strategies differ across model families and scales, LoongForge adopts a multi-backend archit
> L55: - **Megatron Backend** — For LLM, VLM, and diffusion models, extended with MoE parallelism, per-component heterogen

## 星数曲线

```mermaid
xychart-beta
    title "baidu-baige/LoongForge 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 840 --> 1134
    line [864, 867, 873, 881, 888, 901, 922, 933, 942, 948, 956, 970, 990, 1005, 1015, 1030, 1037, 1039, 1043, 1051, 1062, 1066, 1079, 1093, 1101, 1110]
```

2026-11-19 864 → 2026-12-18 1,110（+246）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `11c001ccef8b` · [字段定义](../../DATASET.md)*
