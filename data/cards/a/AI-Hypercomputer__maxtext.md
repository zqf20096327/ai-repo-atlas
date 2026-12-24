# AI-Hypercomputer/maxtext

⭐ 2,513 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/AI-Hypercomputer/maxtext) · [官网](https://maxtext.readthedocs.io) · 组织维护

**面向 LLM 研究与生产的 JAX 训练与后训练库**

MaxText 是以纯 Python/JAX 编写的开源 LLM 库与参考实现，面向 Google Cloud TPU 与 GPU 做预训练与后训练。提供 Gemma、Llama、Qwen、DeepSeek、Mistral 等模型库，预训练可扩展至数万芯片规模，后训练支持 SFT、GRPO、GSPO 等技术；RL 采样借助 vLLM。基于 JAX/XLA 编译器实现单主机到大型集群的扩展。安装方式为 PyPI 的 pip 安装或预构建容器镜像，推荐 Python 3.12，main 分支声明非生产就绪。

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

- 支持 Gemma、Llama、DeepSeek、Qwen、Mistral 等模型家族的预训练与后训练
- SFT、GRPO、GSPO 等后训练技术，RL 采样借助 vLLM
- 支持多模态 VLM 训练（Gemma 3/4、Llama 4）
- 提供 Streaming DiLoCo 跨多切片 TPU 集群的分布式训练

## 适用场景

- 在 TPU/GPU 上从零预训练大语言或 MoE 模型
- 对已有模型做 SFT 或 GRPO 等强化学习后训练
- 作为参考实现 fork 后修改训练自己的模型

## 场景标签

`模型训练` `微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L9: MaxText is a high performance, highly scalable, open-source LLM library and reference implementation written in pure
> L11: MaxText provides a library of high performance models to choose from, including Gemma, Llama, DeepSeek, Qwen, and M
> L93: MaxText leverages JAX AI libraries and presents a cohesive and comprehensive demonstration of training at scale by 

## 星数曲线

```mermaid
xychart-beta
    title "AI-Hypercomputer/maxtext 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2469 --> 2517
    line [2473, 2477, 2478, 2480, 2481, 2485, 2490, 2494, 2495, 2498, 2500, 2502, 2504, 2505, 2506, 2507, 2508, 2511, 2513, 2513]
```

2026-11-25 2,473 → 2026-12-24 2,513（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `73661ad2ec53` · [字段定义](../../DATASET.md)*
