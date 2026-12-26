# areal-project/AReaL

⭐ 5,989 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/areal-project/AReaL) · [官网](https://areal-ai.io) · 组织维护 · 中文 README

**面向 LLM Agent 应用的异步强化学习训练系统**

AReaL 是一个大规模异步强化学习系统，连接基础模型训练与 Agent 类应用，定位为面向开发者和研究者的 RL 基础设施。采用全异步训练范式，2.0 版本重构为微服务架构，划分训练、推理、Agent 与权重更新服务。支持 GRPO/PPO/DAPO/DPO/SFT 等 16 种算法，Qwen 等模型家族与 Megatron/FSDP 训练后端及 vLLM/SGLang 推理后端。通过替换 base_url 即可接入黑盒 Agent 应用；提供轻量版 AReaL-lite 与 Huawei Ascend NPU 分支。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全异步 RL 训练范式，支持 16 种算法（GRPO/PPO/DAPO/DPO/SFT 等）
- 黑盒 Agent 应用接入：替换 base_url 即可，无需改代码
- 支持 Megatron/FSDP/Archon 训练后端与 vLLM/SGLang 推理后端
- 提供 AReaL-lite 轻量版与 Huawei Ascend NPU 支持分支

## 适用场景

- 训练数学推理、代码生成、搜索类 Agent 模型
- 将现有 agentic 框架接入 RL 训练流程
- 在 Ray 集群或云环境（SkyPilot/GCP/AWS）上运行大规模 RL 实验
- 进行 RLHF 奖励建模与 VLM 视觉推理训练

## 场景标签

`模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L8: **AReaL** is a reinforcement learning (RL) infrastructure designed to bridge foundation
> L16: AReaL’s mission is to make building AI agents **accessible, efficient, and
> L36: **\[2026/07/01\]** 🎉 We release **AReaL 2.0**, a major architectural milestone. This

## 星数曲线

```mermaid
xychart-beta
    title "areal-project/AReaL 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5933 --> 5994
    line [5938, 5940, 5941, 5942, 5943, 5946, 5947, 5948, 5949, 5954, 5960, 5962, 5965, 5966, 5969, 5975, 5978, 5979, 5980, 5982, 5985, 5987, 5989]
```

2026-11-27 5,938 → 2026-12-26 5,989（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `99ad5388b0f6` · [字段定义](../../DATASET.md)*
