# AI-Hypercomputer/maxtext

⭐ 2,495 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/AI-Hypercomputer/maxtext) · [官网](https://maxtext.readthedocs.io) · 组织维护

**面向开发者/科研的 JAX LLM 训练库，支持预训练与后训练**

纯 Python/JAX 编写的开源 LLM 库与参考实现，面向 Google Cloud TPU 与 GPU 进行训练。内置 Gemma、Llama、DeepSeek、Qwen、Mistral 等模型库，支持预训练（可扩展至数万芯片）与后训练（SFT、GRPO、GSPO 等 RL 技术），并提供多模态 VLM 训练。通过 JAX 与 XLA 编译器实现从单机到大型集群的扩展；RL 采样依赖 vLLM。推荐从 PyPI 安装或使用预构建容器镜像。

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

- 支持 Gemma、Llama、DeepSeek、Qwen、Mistral 等多家族模型的预训练与后训练
- SFT 与 GRPO/GSPO 强化学习后训练，多主机 TPU 支持
- 基于 JAX/XLA，从单主机扩展到数万芯片规模的集群
- 提供 lm-eval、evalchemy 等评测框架对接与 checkpoint 转换

## 适用场景

- 在 TPU/GPU 上从零预训练自有大模型
- 对开源或专有模型做 SFT 或强化学习后训练
- 作为参考实现 fork 后修改来实验模型架构
- 训练后转换 checkpoint 并用 vLLM 部署服务

## 场景标签

`模型训练` `微调` `强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: MaxText is a high performance, highly scalable, open-source LLM library and reference implementation written in pure
> L11: MaxText provides a library of high performance models to choose from, including Gemma, Llama, DeepSeek, Qwen, and M
> L102: If you are post-training a model, whether it is proprietary or open source, MaxText provides a scalable framework 

## 星数曲线

```mermaid
xychart-beta
    title "AI-Hypercomputer/maxtext 星数(近 23 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 2445 --> 2499
    line [2449, 2458, 2462, 2461, 2460, 2461, 2462, 2464, 2466, 2469, 2468, 2469, 2472, 2473, 2477, 2478, 2480, 2481, 2485, 2490, 2494, 2495, 2495]
```

2026-11-06 2,449 → 2026-12-06 2,495（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0ee703317b6e` · [字段定义](../../DATASET.md)*
