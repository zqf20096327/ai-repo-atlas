# byvfx/rodeo

⭐ 4 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/byvfx/rodeo) · 个人维护

**面向 VFX 破坏镜头的刚体与断裂求解器（Houdini 节点）**

一个刚体与断裂的研究性求解器，最初尝试将 NeDO 的学习型优化器迁移到刚体（基于 Affine Body Dynamics），结果为负：学习部分未带来加速，现以经典求解器形式呈现，包含仿射体核心、NeDO 接触模型、无交截断、可断裂的胶合与关节约束，用牛顿法求解。提供 Houdini 求解器节点供破坏镜头使用，支持 Newton 与共轭梯度两种求解路径，并与 Bullet 进行了多场景对比与基准记录。状态为第 4 阶段进行中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Houdini 求解器节点，读取胶合与 Soft 约束
- 两种求解路径：稠密矩阵 Newton 与共轭梯度迭代
- 接触项以 Warp kernels 实现，单步时间约减半
- 多场景基准结果目录随仓库提供

## 适用场景

- Houdini 中制作刚体破坏与断裂镜头
- 需要保证碎片无穿透重叠的模拟场景
- 对比与复现刚体求解器的基准实验

## 场景标签

 · 领域:计算机图形学/物理仿真

## 证据(README 行号)

> L12: A research solver for rigid bodies and fracture, with a Houdini solver node for destruction shots. It started as an
> L15: freedom per body). The learned part did not pay (see The network: a negative result).
> L20: > Houdini node exist and are tested. Once the classical solver was tuned, the network no longer made it faster, so 

## 星数曲线

```mermaid
xychart-beta
    title "byvfx/rodeo 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-31 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3cbc76981a99` · [字段定义](../../DATASET.md)*
