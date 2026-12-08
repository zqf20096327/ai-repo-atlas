# baidu-baige/LoongForge

⭐ 1,039 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/baidu-baige/LoongForge) · [官网](https://baidu-baige.github.io/LoongForge/) · 组织维护 · 中文 README

**百度开源的训练框架：在 GPU/昆仑 XPU 上训练 LLM/VLM/扩散与具身模型**

百度智能云千帆团队开源的训练框架，基于 Megatron-LM 与 torch-native 双后端：Megatron 后端服务 LLM、VLM 与扩散模型的大规模预训练、mid-training、SFT 与 LoRA，torch-native 后端以 DDP/ZeRO-1/FSDP/HSDP 训练 Pi0.5、GR00T、DreamZero 等具身模型。提供 40+ 模型的即用配置、checkpoint 转换与数据预处理工具、LIBERO 等仿真器闭环评测，统一 Docker 镜像分发，支持 NVIDIA GPU 与昆仑 XPU。源自 AIAK-Training-LLM。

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

- Megatron 与 torch-native 双后端架构，覆盖 LLM/VLM/扩散/具身四类模型
- 支持 MoE 并行优化、FP8 训练、长序列 Context Parallel
- 具身模型统一数据加载（LeRobot v2/v3）、训练与 LIBERO/CALVIN 等仿真评测
- Megatron 与 HuggingFace 离线双向转换及在线原生读写

## 适用场景

- 在 NVIDIA GPU 或昆仑 XPU 集群上预训练或微调开源大模型
- 训练 Vision-Language-Action 具身模型并在仿真器中评测
- 组装自定义 VLM（可互换 ViT 与 LLM 组件）
- 对扩散模型做长视频序列的分布式训练

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L33: **LoongForge** is an open-source training framework developed by the Baidu AI Cloud Baige team, built to deliver fa
> L55: - **Megatron Backend** — For LLM, VLM, and diffusion models, extended with MoE parallelism, per-component heterogen
> L56: - **torch-native Backend** — For embodied models (VLA and WAM). Built on native PyTorch with **DDP / ZeRO-1 / FSDP 

## 星数曲线

```mermaid
xychart-beta
    title "baidu-baige/LoongForge 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 811 --> 1057
    line [831, 835, 837, 839, 840, 845, 847, 848, 860, 864, 867, 873, 881, 888, 901, 922, 933, 942, 948, 956, 970, 990, 1005, 1015, 1030, 1037, 1037]
```

2026-11-08 831 → 2026-12-08 1,037（+206）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `2c58d9f64de0` · [字段定义](../../DATASET.md)*
