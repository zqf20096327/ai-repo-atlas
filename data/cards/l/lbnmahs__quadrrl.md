# lbnmahs/quadrrl

⭐ 19 · Jupyter Notebook · BSD-3-Clause · 推送 2026-12-03 · [GitHub](https://github.com/lbnmahs/quadrrl) · 个人维护

**面向研究者的四足机器人强化学习训练与基准评测库**

Quadrrl 是一个面向足式与轮足混合四足机器人的训练与基准评测库，包含基于深度强化学习的运动控制训练任务，覆盖平坦与粗糙地形。内置 11 种机器人环境的任务注册（Anymal C/D、Spot、Unitree Go2/B2/Go2W/B2W、Deeprobotics Lite3/M20、Zsibot 等），支持 RSL-RL、RL Games、SKRL、HARL 四种 RL 框架，并附带性能分析 Notebook 与引用文献。要求 NVIDIA CUDA GPU、Isaac Lab 与 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 11 种足式/轮足四足机器人环境（Anymal、Spot、Unitree、Deeprobotics、Zsibot）
- 接入 4 种 RL 框架：RSL-RL（默认，含 PPO）、RL Games、SKRL、HARL
- 覆盖平坦与粗糙地形的速度跟踪训练任务
- 提供单智能体与多智能体训练及性能分析 Notebook

## 适用场景

- 为不同形态的四足机器人训练运动控制策略
- 在统一基准下评测足式与轮足形态的性能差异
- 科研论文复现与引用（附 BibTeX）

## 场景标签

`强化学习` `模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L14: **Quadrrl** is a training and benchmarking library for both legged and wheeled-legged quadruped robots. It includes
> L65: - **RSL-RL** - Default framework with PPO support

## 星数曲线

```mermaid
xychart-beta
    title "lbnmahs/quadrrl 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-23"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-24 18 → 2026-12-23 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e91f77de3f11` · [字段定义](../../DATASET.md)*
