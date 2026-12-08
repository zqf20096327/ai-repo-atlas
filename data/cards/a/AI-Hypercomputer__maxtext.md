# AI-Hypercomputer/maxtext

⭐ 2,495 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/AI-Hypercomputer/maxtext) · [官网](https://maxtext.readthedocs.io) · 组织维护

**面向模型训练者的 JAX LLM 预训练与后训练库**

纯 Python/JAX 编写的开源 LLM 库与参考实现，面向 Google Cloud TPU 与 GPU 进行训练。提供 Gemma、Llama、DeepSeek、Qwen、Mistral、Kimi 等模型库，支持从单主机到数万芯片规模的预训练，以及 SFT、GRPO、GSPO 等后训练技术；RL 采样借助 vLLM，多模态支持 Gemma 3/4 与 Llama 4 VLM。可从 PyPI 安装或使用预构建容器镜像，推荐 Python 3.12；也提供无 GCP 依赖的 decoupled 模式。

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

- 支持最高数万芯片的分布式预训练与 SFT/GRPO/GSPO 后训练
- 内置 Gemma、Llama、DeepSeek、Qwen、Kimi、GLM 等多厂商模型实现
- 支持 Gemma 3/4 与 Llama 4 多模态 VLM 训练
- 提供 Streaming DiLoCo 跨多 TPU slice 低通信训练

## 适用场景

- 在 TPU/GPU 上从零预训练或改造开源大模型
- 对已有模型做 SFT 或强化学习后训练
- 训练后导出 checkpoint 用 vLLM 部署服务
- 在大规模 MoE 模型上做分布式训练实验

## 场景标签

`模型训练` `微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L9: MaxText is a high performance, highly scalable, open-source LLM library and reference implementation written in pure
> L11: MaxText provides a library of high performance models to choose from, including Gemma, Llama, DeepSeek, Qwen, and M
> L91: MaxText leverages JAX AI libraries and presents a cohesive and comprehensive demonstration of training at scale by 

## 星数曲线

```mermaid
xychart-beta
    title "AI-Hypercomputer/maxtext 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-08"]
    y-axis "stars" 2455 --> 2498
    line [2458, 2462, 2461, 2460, 2461, 2462, 2464, 2466, 2469, 2468, 2469, 2472, 2473, 2477, 2478, 2480, 2481, 2485, 2490, 2494, 2495, 2495]
```

2026-11-08 2,458 → 2026-12-08 2,495（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `7892fa8115f7` · [字段定义](../../DATASET.md)*
