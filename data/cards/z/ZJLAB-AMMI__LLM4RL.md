# ZJLAB-AMMI/LLM4RL

⭐ 81 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/ZJLAB-AMMI/LLM4RL) · [官网](https://arxiv.org/pdf/2306.03604.pdf) · 组织维护 · 中文 README

**论文复现代码：用 RL 决定 agent 何时咨询远程 LLM**

这是论文《Enabling Intelligent Interactions between an Algorithm Agent and LLMs: A Reinforcement Learning Approach》的配套代码库，用于复现论文实验。核心机制是训练一个基于强化学习（PPO、VPG）的中介模型，判断算法智能体何时需要向远程部署的 LLM（实验中使用 Vicuna-7B-v1.1）请求高层指令，以减少与 LLM 的交互次数和成本。实验在 4 个 MiniGrid 迷宫环境中进行，提供 main.py 统一入口运行训练、评估与三种基线，日志通过 TensorBoard 记录。LLM 部署依赖外部指引（FastChat），README 未给出完整环境依赖说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 PPO/VPG 训练中介模型，决定何时向 LLM 请求高层指令
- 支持 4 个 MiniGrid 环境（SimpleDoorKey/KeyInBox/RandomBoxKey/ColoredDoorKey）
- main.py 统一入口支持训练、评估及 hard-code/always/random 基线
- 默认启用 TensorBoard 日志，支持恢复训练

## 适用场景

- 复现论文中 agent 与 LLM 交互成本优化的实验结果
- 研究如何减少智能体调用远程 LLM 的频率与费用
- 在 MiniGrid 任务上测试中介模型对随机环境的鲁棒性

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: Large language models (LLMs) encode a vast amount of world knowledge acquired from massive text datasets. Recent stu
> L77: * PPO, VPG with ratio objective and with log likelihood objective

## 星数曲线

```mermaid
xychart-beta
    title "ZJLAB-AMMI/LLM4RL 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 80 --> 82
    line [81, 81]
```

2026-12-09 81 → 2026-12-10 81（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4979ce86b785` · [字段定义](../../DATASET.md)*
