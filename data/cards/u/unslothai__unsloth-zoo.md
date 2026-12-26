# unslothai/unsloth-zoo

⭐ 379 · Python · LGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/unslothai/unsloth-zoo) · [官网](https://unsloth.ai/) · 组织维护

**Unsloth 微调库的工具函数集合**

unsloth-zoo 是 Unsloth 微调框架的配套工具库（Utils for Unsloth）。README 主要围绕 Unsloth 本身展开：支持对 gpt-oss、Gemma 3n、Qwen3、Llama 4、Mistral 等模型进行全量微调、预训练、4/8/16-bit 训练以及 GRPO、DPO、PPO 等强化学习训练；内核使用 OpenAI Triton 语言编写，自带手动反向传播引擎；训练结果可导出为 GGUF 格式或上传至 Ollama、vLLM、Hugging Face。提供 pip、Conda、Docker 安装方式与免费 Colab/Kaggle notebook。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持全量微调、预训练、4-bit/8-bit/16-bit 训练
- RL 训练覆盖 DPO、GRPO、PPO、ORPO、KTO、SimPO
- 内核以 Triton 编写并含手动反向传播引擎
- 可导出 GGUF 并上传至 Ollama/vLLM/Hugging Face

## 适用场景

- 在有限显存的 NVIDIA GPU 上微调开源大模型
- 用 GRPO 训练自己的推理模型
- 微调后将模型导出为 GGUF 供本地推理

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L6: ### Unsloth Zoo - Utils for Unsloth! Finetune gpt-oss, Gemma 3n, Qwen3, Llama 4, & Mistral 2x faster with 80% less V
> L74: ## ⭐ Key Features
> L77: - All kernels written in OpenAI's Triton language. **Manual backprop engine**.

## 星数曲线

```mermaid
xychart-beta
    title "unslothai/unsloth-zoo 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 361 --> 380
    line [362, 364, 365, 366, 367, 366, 368, 370, 371, 373, 374, 376, 377, 378, 379, 379]
```

2026-11-27 362 → 2026-12-26 379（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b545d898861b` · [字段定义](../../DATASET.md)*
