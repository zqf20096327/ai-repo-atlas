# baidu-baige/LoongForge

⭐ 1,156 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/baidu-baige/LoongForge) · [官网](https://baidu-baige.github.io/LoongForge/) · 组织维护 · 中文 README

**训练 LLM/VLM/扩散/具身模型的高性能框架**

百度智能云千帆团队开源的训练框架，源自 AIAK-Training-LLM。采用多后端架构：Megatron 后端面向 LLM/VLM/扩散模型，torch-native 后端面向具身模型（VLA/WAM），支持 DDP/ZeRO-1/FSDP/HSDP 分布式策略。提供 40+ 开源模型的配置与启动脚本、checkpoint 转换与数据预处理工具，覆盖预训练、mid-training、SFT 与 LoRA。在 NVIDIA GPU 与昆仑 XPU 上运行；具身栈提供数据处理、训练与在 LIBERO/RoboTwin 等仿真器中的并行评测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Megatron 与 torch-native 双后端架构，覆盖 LLM/VLM/扩散与具身模型
- 支持预训练、mid-training、SFT 与 LoRA，含 40+ 模型的现成配置
- 具身模型统一评测：LIBERO/CALVIN/SimplerEnv 等仿真器闭环与并行评测
- MoE 专家负载均衡（TAOT）与 FP8 训练/通信优化

## 适用场景

- 在 GPU 或昆仑 XPU 集群上做大模型预训练与 SFT
- 训练 Pi0.5/GR00T 等 VLA 具身模型并做仿真评测
- 将第一人称操作视频转成 LeRobot 格式机器人训练数据

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L33: **LoongForge** is an open-source training framework developed by the Baidu AI Cloud Baige team, built to deliver fa
> L51: Since optimal training strategies differ across model families and scales, LoongForge adopts a multi-backend archit
> L175: Built on the Megatron backend, supporting large-scale pre-training and SFT for LLMs and VLMs, as well as diffusion

## 星数曲线

```mermaid
xychart-beta
    title "baidu-baige/LoongForge 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 899 --> 1179
    line [922, 933, 942, 948, 956, 970, 990, 1005, 1015, 1030, 1037, 1039, 1043, 1051, 1062, 1066, 1079, 1093, 1101, 1110, 1124, 1137, 1149, 1154, 1155, 1154, 1156]
```

2026-11-26 922 → 2026-12-25 1,156（+234）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `dca8327a0a8e` · [字段定义](../../DATASET.md)*
