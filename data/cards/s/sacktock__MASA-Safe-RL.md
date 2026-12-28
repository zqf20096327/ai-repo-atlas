# sacktock/MASA-Safe-RL

⭐ 17 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/sacktock/MASA-Safe-RL) · [官网](https://sacktock.github.io/MASA-Safe-RL/) · 个人维护

**单/多智能体安全强化学习模块化库，统一约束接口**

MASA-Safe-RL 是基于 Gymnasium 与 PettingZoo 接口构建的安全强化学习库：用户提供环境、标记函数与代价函数，库将其包装为有状态约束监视器与可选 shield，再以算法无关的 learner 进行训练。安全规格独立于环境之外，同一环境可在不同约束下评估而无需修改。支持 CMDP、LTL、PCTL、概率安全等多种约束，35 个单/多智能体基准环境，含 JAX 实现的 PPO/A2C/TRPO/CPO 等算法，并提供 masa CLI、TensorBoard/W&B 日志与教程 notebook。项目处于 pre-1.0 阶段，API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 多种约束形式：CMDP、LTL（DFA）、PCTL、概率安全与 reach-avoid
- 确定性 shield 与概率 shielding，支持多智能体联盟 shield
- JAX 实现的 PPO/A2C/TRPO/CPO 及拉格朗日变体，35 个基准环境
- masa CLI、TensorBoard/W&B 日志与教程 notebook

## 适用场景

- 在同一环境下对比不同安全约束的 RL 训练效果
- 训练带约束的多智能体强化学习智能体
- 运行安全 RL 基准测试并记录训练指标

## 场景标签

`强化学习` `多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L11: MASA-Safe-RL (Multi- and Single-Agent Safe RL) is a modular library for safe reinforcement learning, built on the G
> L15: - **Algorithms:** tabular safe RL baselines; JAX implementations of PPO, A2C, TRPO, CPO and Lagrangian variants; an
> L16: - **Environments:** 35 single- and multi-agent benchmarks, from gridworlds and matrix games to continuous control.

## 星数曲线

```mermaid
xychart-beta
    title "sacktock/MASA-Safe-RL 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-07", "2026-12-10", "2026-12-26", "2026-12-28"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 17, 17]
```

2026-11-29 16 → 2026-12-28 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f236788aceaa` · [字段定义](../../DATASET.md)*
