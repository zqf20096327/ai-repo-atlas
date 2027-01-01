# Aeternifrigus/mining-ml-lab

⭐ 3 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Aeternifrigus/mining-ml-lab) · [官网](https://aeternifrigus.github.io/mining-ml-lab/) · 个人维护

**露天采矿机器学习价值的分阶段仿真研究仓库**

以仿真方式分六个阶段检验机器学习在露天采矿决策中的作用：品位估计、堆场取料与配矿、运输队列预测、卡车调度以及何时钻孔。方法对比包括手工规则、滚动 MILP 规划器与 Stable-Baselines3 PPO，并设置预注册的机会门（opportunity gate）区分调参、验证与最终评估，多数阶段的 RL 结果未通过预设门槛。作者为 Aeternifrigus，属个人研究型仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个阶段覆盖堆场、品位修正、漂移适应、调度仿真与钻孔决策
- 对比 richest_first/blend_greedy 规则、滚动 MILP 与 PPO（250k/500k 步）
- 使用预注册准则与统一的矿山种子进行调参/验证/终测分离
- 早期堆场实验基于 MineLib Newman1 几何与生成的运行条件

## 适用场景

- 复现或检验 RL 与 MILP 在堆场配矿决策上的对比
- 搭建露天矿卡车调度与 ROM 库存缓冲仿真
- 评估钻孔获取品位信息的价值门槛

## 场景标签

`强化学习` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: A staged simulation study of machine learning in open-pit mining. The work starts with conventional mine-planning be
> L103: |`ppo` / `ppo_500k`|the same observation vector (`src/minerl/env.py`)|Stable-Baselines3 PPO, 250k and 500k steps|

## 星数曲线

```mermaid
xychart-beta
    title "Aeternifrigus/mining-ml-lab 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bc030f660ceb` · [字段定义](../../DATASET.md)*
