# IDSIA-papers/HHMARL_AirCombat

⭐ 28 · Python · 推送 2026-11-09 · [GitHub](https://github.com/IDSIA-papers/HHMARL_AirCombat) · 组织维护

**科研代码库：分层多智能体强化学习模拟空战**

论文官方实现：在 JSBSim 飞行动力学环境上，先以课程学习训练单技能低层策略（track/cannon/escape，L1–L4），再训练高层 commander 策略为每架飞机分配低层策略。内置自实现的 MAPPO、MASPO 与 MARS 算法，支持 F16/A4 混编异构编队、GRU 循环与跨智能体注意力。渲染默认 PyGame，推理可切换基于 Skybolt 的 FlightSim 渲染器并支持人工操纵杆接管。运行需 Python 3.12，训练课程需手动逐级恢复检查点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段分层训练：低层技能课程学习 + 高层 commander 协同策略
- 自带 MAPPO/MASPO/MARS 实现，支持 GRU 与跨智能体注意力
- F16/A4 异构机型混编配置（YAML configs）
- PyGame 与 Skybolt/FlightSim 双渲染器，支持人工接管对局

## 适用场景

- 复现论文中的分层 MARL 空战实验
- 研究异构多智能体协同与课程学习策略
- 基于 JSBSim 环境开展空战对抗策略训练与评估

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L2: 3D Heterogeneous Hierarchical MARL for realistic Air Combat Simulation. This is the official implementation of this 
> L8: Training proceeds in two stages on top of a JSBSim-based flight dynamics environment:

## 星数曲线

```mermaid
xychart-beta
    title "IDSIA-papers/HHMARL_AirCombat 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-22", "2026-12-26"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-27 26 → 2026-12-26 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `860704687724` · [字段定义](../../DATASET.md)*
