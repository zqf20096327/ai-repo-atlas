# dualverse-ai/pocketrl

⭐ 149 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/dualverse-ai/pocketrl) · [官网](https://dualverse-ai.github.io/pocketrl/) · 组织维护

**面向 LLM 调优者的低成本 RLVR 训练库：7B 单卡 RTX 5090 可训**

PocketRL 是一个内存高效、面向 RLVR（可验证奖励强化学习）训练的开源代码库。通过 ActGRA 梯度投影（rank-128 基、QR 分解、每 8 次更新刷新）压缩优化器状态，并用 16-bit 权重加 4-bit 舍入余量替代 32-bit 主权重、让生成与训练共享同一份权重，将 7B 训练的常驻显存从 113 GiB 降到 18 GiB。提供 CLI 训练/评测命令、YAML 配方、超参覆盖、自定义任务奖励接口和 Weights & Biases 日志集成；模型检查点发布在 Hugging Face。支持 Apple Silicon 的 MPS 后端，训练默认在 RTX 5090/H100 上进行，无 Docker 安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7B RL 单张 RTX 5090 训练，27B 用四张 RTX 5090，无需 CPU offload
- ActGRA 梯度投影使 7B 优化器显存从 56.7 GiB 降至 0.6 GiB
- 生成与训练共享 16-bit 权重，用打包余量保留小更新
- 支持自定义任务：传入 JSONL 数据与 Python 奖励函数即可训练

## 适用场景

- 在消费级 GPU 上对 Qwen 数学模型做 RLVR 训练
- 在自己的 prompt/奖励任务上复用 RL 训练流程
- 在 H100 上运行 RL 训练并对比多种梯度压缩方法

## 场景标签

`强化学习` `微调` · 领域:训练与推理

## 证据(README 行号)

> L12: PocketRL is a memory-efficient, low-cost RLVR code base. It trains a 7B model with RL on **one RTX 5090** in **7.3 
> L353: ## Quickstart
> L451: Pass a dataset of `prompt` rows and a Python function that scores the sampled answers. Any extra fields, such as `

## 星数曲线

```mermaid
xychart-beta
    title "dualverse-ai/pocketrl 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 37 --> 161
    line [47, 102, 115, 121, 124, 132, 137, 142, 147, 149, 150, 151, 142, 143, 144, 145, 147, 149, 149]
```

2026-12-02 47 → 2026-12-28 149（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `225eef30e82d` · [字段定义](../../DATASET.md)*
