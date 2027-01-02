# Goekdeniz-Guelmez/mlx-lm-lora

⭐ 482 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Goekdeniz-Guelmez/mlx-lm-lora) · [官网](https://goekdeniz-guelmez.github.io/mlx-lm-lora/) · 个人维护

**在 Apple Silicon 上本地微调大语言模型的 MLX 训练工具**

基于 MLX 的本地 LLM 训练工具，面向在 Apple Silicon 上运行训练的用户。支持 LoRA、DoRA、全参数与量化训练（QLoRA/QAT），覆盖 SFT、DPO、ORPO、CPO、GRPO、PPO、FTPO 等多种训练算法，兼容 MLX-LM 支持的全部模型。通过 `mlx_lm_lora.train` 命令行或 YAML 配置驱动，支持 prompt-masking、梯度累积、分布式梯度平均与 adapter 检查点；示例 notebook 位于独立仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 LoRA/DoRA/全参数/量化训练及 QAT（2-16 bit）
- 训练算法覆盖 SFT、DPO、ORPO、CPO、GRPO、GSPO、PPO、FTPO 等 15 种以上
- 训练 MLX-LM 支持的全部模型（Llama、Mistral、Qwen、Gemma 等）
- 支持 YAML 配置、自定义奖励函数与分布式梯度平均

## 适用场景

- 在 Mac 上本地微调开源 LLM
- 用偏好数据做 DPO/ORPO 对齐训练
- 用 GRPO 做基于奖励的强化训练

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L10: With MLX-LM-LoRA you can, train Large Language Models locally on Apple Silicon using MLX. Training works with all m
> L20: ## Supported Training Methods
> L87: pip install -U mlx-lm-lora

## 星数曲线

```mermaid
xychart-beta
    title "Goekdeniz-Guelmez/mlx-lm-lora 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 473 --> 483
    line [476, 475, 474, 475, 476, 478, 479, 481, 482, 482]
```

2026-12-03 476 → 2027-01-02 482（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c9c609ca2f3f` · [字段定义](../../DATASET.md)*
