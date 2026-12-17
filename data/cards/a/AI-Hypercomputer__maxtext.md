# AI-Hypercomputer/maxtext

⭐ 2,505 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/AI-Hypercomputer/maxtext) · [官网](https://maxtext.readthedocs.io) · 组织维护

**面向研究/生产团队的 JAX 大模型训练与后训练库**

MaxText 是纯 Python/JAX 编写的开源 LLM 库与参考实现，针对 Google Cloud TPU 和 GPU 进行预训练与后训练。提供 Gemma、Llama、DeepSeek、Qwen、Mistral 等模型库，支持数万芯片规模的预训练及 SFT、GRPO、GSPO 等后训练技术。构建于 Flax、Tunix、Orbax、Optax、Grain 等 JAX 生态组件之上，从单主机扩展到大型集群。推荐 Python 3.12，支持 PyPI 安装或预构建容器镜像，另提供无 GCP 依赖的解耦模式。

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

- 支持多种主流开源模型（Gemma/Llama/DeepSeek/Qwen/Mistral 等）的预训练与后训练
- 基于 JAX 与 XLA 编译器，单主机至大型集群运行
- 支持 SFT、GRPO、GSPO 等后训练技术，RL 采样经由 vLLM
- 提供 agent skills 库（model-bringup、maxtext-goodput 等工作流）供 AI 编码助手使用

## 适用场景

- 在 TPU/GPU 上从零预训练自定义 LLM 或 MoE 模型
- 对开源或专有模型做 SFT/RL 后训练
- 以参考实现为基础 fork 修改开展大规模训练研究
- 将后训练后的模型通过 vLLM 部署服务

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L9: MaxText is a high performance, highly scalable, open-source LLM library and reference implementation written in pure
> L11: MaxText provides a library of high performance models to choose from, including Gemma, Llama, DeepSeek, Qwen, and M
> L104: If you are post-training a model, whether it is proprietary or open source, MaxText provides a scalable framework 

## 星数曲线

```mermaid
xychart-beta
    title "AI-Hypercomputer/maxtext 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2463 --> 2508
    line [2466, 2469, 2468, 2469, 2472, 2473, 2477, 2478, 2480, 2481, 2485, 2490, 2494, 2495, 2498, 2500, 2502, 2504, 2505, 2505]
```

2026-11-18 2,466 → 2026-12-17 2,505（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `0ed3dcf7a50a` · [字段定义](../../DATASET.md)*
