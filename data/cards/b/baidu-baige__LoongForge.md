# baidu-baige/LoongForge

⭐ 1,110 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/baidu-baige/LoongForge) · [官网](https://baidu-baige.github.io/LoongForge/) · 组织维护 · 中文 README

**面向开发者的 LLM/VLM/扩散/具身模型训练框架**

百度智能云千帆团队开源的训练框架，基于 Megatron-LM 与 torch-native 双后端架构：Megatron 后端服务 LLM/VLM/扩散模型的预训练、mid-training、SFT 与 LoRA，torch-native 后端以 DDP/ZeRO-1/FSDP/HSDP 训练 VLA/WAM 具身模型，并内置 LIBERO 等仿真器的闭环评测模块。提供 40+ 模型的配置与启动脚本、checkpoint 转换与数据预处理工具，提供预构建 Docker 镜像，支持 NVIDIA GPU 与昆仑 XPU。前身为 AIAK-Training-LLM。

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

- Megatron 与 torch-native 双后端，覆盖 LLM/VLM/扩散/具身四类模型
- 支持预训练、mid-training、SFT 与 LoRA 四种训练范式
- 具身模型数据、训练、评测一体化，含 ego2robot 数据生成管线
- Megatron ↔ HuggingFace 双向离线转换与在线原生加载

## 适用场景

- 在 NVIDIA GPU 或昆仑 XPU 集群上做大规模 LLM 预训练与 SFT
- 训练 Pi0.5、GR00T 等 VLA 机器人模型
- 在 LIBERO/RoboTwin 等仿真环境中评测训练后的策略
- 组装自定义 VLM（如 GLM + 第三方 ViT 组件）

## 场景标签

`模型训练` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L33: **LoongForge** is an open-source training framework developed by the Baidu AI Cloud Baige team, built to deliver fa
> L55: - **Megatron Backend** — For LLM, VLM, and diffusion models, extended with MoE parallelism, per-component heterogen
> L79: - **[2026/07]** 🤖 Released **LoongForge-Embodied**, a torch-native DDP/FSDP training subsystem for embodied models 

## 星数曲线

```mermaid
xychart-beta
    title "baidu-baige/LoongForge 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 836 --> 1125
    line [860, 864, 867, 873, 881, 888, 901, 922, 933, 942, 948, 956, 970, 990, 1005, 1015, 1030, 1037, 1039, 1043, 1051, 1062, 1066, 1079, 1093, 1101]
```

2026-11-18 860 → 2026-12-17 1,101（+241）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `2330c7b3c5e5` · [字段定义](../../DATASET.md)*
