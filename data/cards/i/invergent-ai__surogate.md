# invergent-ai/surogate

⭐ 901 · C++ · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/invergent-ai/surogate) · [官网](https://surogate.ai) · 组织维护

**面向开发者的 C++/CUDA LLM 训练与推理服务一体工具包**

以原生 C++/CUDA 实现的 LLM 训练与推理服务工具包，两个引擎共用一套工作流：训练侧支持预训练、SFT 全量微调、LoRA/QLoRA、GRPO 强化学习、DPO 偏好训练、知识蒸馏、多 GPU/多节点（ZeRO 分片、Ray）与 MoE 训练；推理侧以 GGUF/BF16/FP8/NVFP4 精度提供并发 HTTP API 服务。可通过系统 RAM 运行超出显存容量的模型。README 大篇幅给出与 vLLM、llama.cpp、Unsloth 在 RTX 5090、H100、DGX Spark 上的吞吐对比表，含双方引擎与测试方法说明。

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

- 训练与推理一体：预训练、SFT、LoRA/QLoRA、GRPO、DPO、蒸馏到 HTTP API 服务
- 原生精度配方：BF16、混合 FP8、Blackwell NVFP4，可配置模型/梯度/适配器精度
- 多 GPU/多节点：ZeRO 分片、流水线并行（无 NVLink/P2P 的系统）、Ray 多节点训练
- 利用系统 RAM 运行超出单卡容量的模型（experts in host RAM）

## 适用场景

- 在自己的 NVIDIA GPU 上做 LoRA/QLoRA 微调并直接部署服务
- GRPO/DPO 后训练实验与知识蒸馏
- 低精度（FP8/NVFP4）推理服务多用户并发请求
- 在无 NVLink 的多卡工作站上训练超过单卡容量的模型

## 场景标签

`模型训练` `微调` `强化学习` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L31: Surogate puts **training and serving in one toolkit**, with dedicated native engines built to push NVIDIA hardware.
> L9:  Native C++/CUDA LLM training and serving: GGUF, NVFP4, BF16, FP8.
> L153: |**GRPO reinforcement learning**|Reward environments, evaluation, and policy updates with native serving; shared-w

## 星数曲线

```mermaid
xychart-beta
    title "invergent-ai/surogate 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18"]
    y-axis "stars" 887 --> 902
    line [888, 892, 895, 896, 895, 896, 897, 898, 899, 900, 901, 901]
```

2026-11-19 888 → 2026-12-18 901（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `88ca624aeaa0` · [字段定义](../../DATASET.md)*
