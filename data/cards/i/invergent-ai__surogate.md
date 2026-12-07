# invergent-ai/surogate

⭐ 898 · C++ · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/invergent-ai/surogate) · [官网](https://surogate.ai) · 组织维护

**面向 LLM 开发者的 C++/CUDA 训练与推理一体工具包**

以 C++/CUDA 实现的 LLM 训练与 serving 工具包，将预训练、SFT 全量微调、LoRA/QLoRA、GRPO 强化学习、DPO 偏好训练、知识蒸馏与 HTTP API 服务整合在同一套工作流中。支持 BF16、FP8、NVFP4 等精度配方、多 GPU 与多节点训练（ZeRO 分片、Ray）、MoE 专家并行，可通过系统 RAM 加载超过单卡容量的模型。面向需要在 NVIDIA GPU 上训练并部署模型的开发者。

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

- 训练与 serving 整合于一个工具包，serving 提供熟悉 HTTP API
- LoRA/QLoRA、GRPO、DPO、知识蒸馏等训练能力，原生 BF16/FP8/NVFP4 精度
- 多 GPU 与多节点训练：ZeRO 分片、Ray、流水线并行、MoE 专家并行
- 可使用系统 RAM 处理超过单卡容量的模型

## 适用场景

- 从零预训练或微调专属模型并直接部署为 HTTP 服务
- 在消费级 GPU（如 RTX 5090）上做 LoRA 微调实验
- 多卡/多节点集群上的大规模并发推理服务
- MoE 模型的训练与部署

## 场景标签

`微调` `模型训练` `强化学习` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9:  Native C++/CUDA LLM training and serving: GGUF, NVFP4, BF16, FP8.
> L31: Surogate puts **training and serving in one toolkit**, with dedicated native engines built to push NVIDIA hardware.
> L156: |**Multi-GPU & multi-node**|Native threaded data parallelism, ZeRO sharding, communication overlap, and Ray for mu

## 星数曲线

```mermaid
xychart-beta
    title "invergent-ai/surogate 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 852 --> 902
    line [856, 885, 886, 887, 888, 892, 895, 896, 895, 896, 897, 898, 898]
```

2026-11-07 856 → 2026-12-07 898（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7cc3330ad277` · [字段定义](../../DATASET.md)*
