# dualverse-ai/pocketrl

⭐ 124 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/dualverse-ai/pocketrl) · [官网](https://dualverse-ai.github.io/pocketrl/) · 组织维护

**低显存 RLVR 训练库：单张 RTX 5090 训 7B 模型 RL**

PocketRL 是一个 RLVR（可验证奖励强化学习）训练代码库，用于对 Qwen 系列模型做低成本 RL 训练与数学基准评测。核心机制：ActGRA 梯度投影压缩优化器状态（7B 优化器显存从 56.7 GiB 降至 0.6 GiB），并以 16-bit 权重加舍入余量替代 32-bit 主权重，生成与训练共享权重，使 7B 训练显存从 113 GiB 降至 18 GiB。提供 CLI 训练/评测命令、配方 YAML、W&B 跟踪及自定义数据集与奖励函数接口；需 Linux、Python ≥3.10、PyTorch ≥2.6。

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

- 7B RL 训练可在单张 RTX 5090 上运行，27B 用四张 RTX 5090
- ActGRA/LoGRA/Dense 三种梯度压缩方法，默认 ActGRA
- 支持自定义 prompt 数据集与 Python 奖励函数（bring your own task）
- 提供三份论文级配方（1.5B/7B/27B）与命令行超参覆盖

## 适用场景

- 在消费级 GPU 上对 7B 模型做 RLVR 数学推理训练
- 用自有数据集和奖励函数训练其他任务
- 复现论文中的低成本 RL 训练结果并评测六个数学基准

## 场景标签

`强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: PocketRL is a memory-efficient, low-cost RLVR code base. It trains a 7B model with RL on **one RTX 5090** in **7.3 
> L339: 1. **ActGRA** compresses the gradient. Each layer's gradient is a sum of outer products with its input activations
> L357: PocketRL needs Linux, Python 3.10 or later and PyTorch 2.6 or later. On RTX 5090s, use a PyTorch build for CUDA 12

## 星数曲线

```mermaid
xychart-beta
    title "dualverse-ai/pocketrl 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 40 --> 131
    line [47, 102, 115, 121, 124]
```

2026-12-02 47 → 2026-12-06 124（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `461497129b87` · [字段定义](../../DATASET.md)*
