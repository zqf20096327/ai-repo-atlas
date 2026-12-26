# DA2I2-SLM/SHM

⭐ 24 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/DA2I2-SLM/SHM) · 组织维护

**面向深度 RL 研究者的线性神经记忆模块实现**

ICLR 2025 论文 Stable Hadamard Memory 的官方源码，提供作为独立 PyTorch 模块（shm.py）的记忆框架，用 Hadamard 积做更新与校准。附两套基准训练脚本：POPGym 的四个记忆密集任务与 Pomdp-baselines 的 Meta RL、长程信用分配任务，并内置 Mamba、mLSTM、FFM、GRU 等基线模型，训练日志用 Tensorboard 输出。安装需自行 git clone 并按基准用 pip 装依赖，GPU 场景建议 CUDA 11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供独立 PyTorch 模块（from shm import SHM）可直接调用
- 附 POPGym 与 Pomdp-baselines 两套基准的完整训练与复现脚本
- 内置 Mamba (S6)、mLSTM、FFM、GPT-2 等多个基线模型
- 注意力无关、可并行、线性复杂度的设计（论文声明）

## 适用场景

- 复现 ICLR 2025 论文的记忆增强 RL 实验结果
- 在 POPGym 任务上对比 SHM 与其他序列记忆基线
- 将 SHM 模块嵌入自己的深度序列模型做研究实验

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L16: **Stable Hadamard Memory (SHM)** framework delivers a breakthrough in scalable and robust memory for deep learning 
> L39: >title={Stable Hadamard Memory: Revitalizing Memory-Augmented Agents for Reinforcement Learning},
> L86: SHM can be used as an independent Pytorch module:

## 星数曲线

```mermaid
xychart-beta
    title "DA2I2-SLM/SHM 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-25", "2026-12-26"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-12-17 23 → 2026-12-26 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f5681e9e6a78` · [字段定义](../../DATASET.md)*
