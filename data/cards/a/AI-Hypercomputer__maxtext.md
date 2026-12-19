# AI-Hypercomputer/maxtext

⭐ 2,507 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/AI-Hypercomputer/maxtext) · [官网](https://maxtext.readthedocs.io) · 组织维护

**面向 LLM 研究与生产的 JAX 训练与后训练库**

纯 Python/JAX 编写的开源 LLM 库与参考实现，面向 Google Cloud TPU 和 GPU 提供预训练（可达数万芯片）与可扩展后训练（SFT、GRPO、GSPO 等强化学习技术）。内置 Gemma、Llama、DeepSeek、Qwen、Mistral 等模型库，基于 JAX 与 XLA 编译器在单机到超大规模集群上运行。提供 vLLM 解码、评估框架（lm-eval、evalchemy）及多模态 VLM 训练支持，训练后可经 vLLM 部署服务。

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

- 支持预训练（最高数万 TPU 芯片）与 SFT/GRPO/GSPO 后训练
- 内置 Gemma、Llama、DeepSeek、Qwen、Mistral 等多厂商模型库
- 支持 Gemma 3/4、Llama 4 多模态 VLM 训练
- 提供 agent skills 库供 AI 编码助手使用（model-bringup、remat 估算等）

## 适用场景

- 在 TPU/GPU 上从零预训练或实验大模型架构
- 对开源或私有模型做可扩展的 SFT 与 RL 后训练
- 将 Hugging Face 模型移植为 JAX 参考实现并做 checkpoint 转换
- 跨多 TPU slice 与低带宽网络做分布式训练

## 场景标签

`模型训练` `微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L9: MaxText is a high performance, highly scalable, open-source LLM library and reference implementation written in pure
> L11: MaxText provides a library of high performance models to choose from, including Gemma, Llama, DeepSeek, Qwen, and M

## 星数曲线

```mermaid
xychart-beta
    title "AI-Hypercomputer/maxtext 星数(近 19 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 2465 --> 2509
    line [2469, 2468, 2469, 2472, 2473, 2477, 2478, 2480, 2481, 2485, 2490, 2494, 2495, 2498, 2500, 2502, 2504, 2505, 2506]
```

2026-11-20 2,469 → 2026-12-19 2,506（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c2af51397640` · [字段定义](../../DATASET.md)*
