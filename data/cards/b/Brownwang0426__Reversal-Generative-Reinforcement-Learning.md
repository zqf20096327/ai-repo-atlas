# Brownwang0426/Reversal-Generative-Reinforcement-Learning

⭐ 10 · Python · MIT · 推送 2026-05-11 · [GitHub](https://github.com/Brownwang0426/Reversal-Generative-Reinforcement-Learning) · 个人维护

**研究者验证无模型无值函数的强化学习方法 RGRL**

RGRL 是一种仅由神经网络构成的强化学习方法：将 agent 视为神经网集成，状态与动作为输入、奖励为目标输出，通过误差反向传播更新动作，再从执行结果中学习，迭代逼近环境。README 给出在 Colab 中运行 main.ipynb 的步骤、以 Cartpole 为例的实验说明、集成网络缓解局部极小的设计理由，并指出当前为离线学习版本、项目处于活跃开发阶段。MIT 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 仅用神经网络、无模型且无值函数的强化学习方法
- 状态/动作/奖励可自定义（支持原始输入与奖励塑形）
- 以 Cartpole 实验展示网络集成规模对性能的影响
- 当前提供离线学习版本，在线学习列为后续工作

## 适用场景

- 复现与学习 RGRL 方法的技术实现
- 在自定义状态、动作与奖励的任务上试验该方法

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: We introduce **R**eversal **G**enerative **R**einforcement **L**earning (**RGRL**), a simple **model-free** and **va
> L5: **RGRL** treats an agent as ***a neural net ensemble*** where ***state*** and ***action*** are ***input*** datum, an

## 星数曲线

```mermaid
xychart-beta
    title "Brownwang0426/Reversal-Generative-Reinforcement-Learning 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `04ef05830c5b` · [字段定义](../../DATASET.md)*
