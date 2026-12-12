# SioKCronin/swarmopt

⭐ 37 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/SioKCronin/swarmopt) · 个人维护

**Python 群体智能优化库：一个接口调用 61 种优化算法**

用 Python 实现的群体优化算法库，核心是 PSO 家族（全局/局部最优、CPSO、模拟退火 PSO 等）并通过内置 nio 扩展包提供 57 种自然启发优化器（灰狼、萤火虫、蚁群、差分进化、水循环等），统一经由 Swarm 接口调用，切换算法只需改 algo 参数。支持 seed 固定保证可复现、通信拓扑（ring/knn-oracle）、消息丢失与欺骗防御、检查点断点续跑（需 Rust 存储扩展）。nio 部分可仅用标准库直接运行，另提供等评估预算的算法对比工具与集体运动模型（Boids/Vicsek）。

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

- 一个 Swarm 接口覆盖 PSO 家族与 57 种 nio 自然启发算法
- seed 可复现：使用独立 numpy.random.Generator，不触碰全局随机状态
- 检查点断点续跑（依赖 rust/persist 的 swarmopt-persist 扩展）
- nio 可仅标准库运行，按比喻家族（swarm/evolutionary/ecological/physical）检索算法

## 适用场景

- 优化神经网络层数与权重等超参数
- 对不同元启发式算法做等评估预算的基准对比
- 教学中逐步演示优化器单次迭代（标准库直跑路径）
- 长时间运行任务中断后从检查点恢复

## 场景标签

 · 领域:机器学习/优化算法

## 证据(README 行号)

> L5: SwarmOpt is a library of swarm optimization algorithms implemented in Python.
> L11: **One interface, 61 algorithms.** Alongside the PSO family, `Swarm` runs 57 nature-inspired optimizers from the bui

## 星数曲线

```mermaid
xychart-beta
    title "SioKCronin/swarmopt 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-13 37 → 2026-12-12 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `cac3f1894498` · [字段定义](../../DATASET.md)*
