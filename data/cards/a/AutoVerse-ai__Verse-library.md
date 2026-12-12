# AutoVerse-ai/Verse-library

⭐ 40 · Jupyter Notebook · NCSA · 推送 2026-12-07 · [GitHub](https://github.com/AutoVerse-ai/Verse-library) · [官网](https://autoverse-ai.github.io/Verse-library/) · 组织维护

**科研用多智能体混合系统建模、仿真与可达集验证库**

Verse 是 UIUC 可靠自主研究组开发的 Python 库，用于对多个决策智能体交互的场景（高速公路车辆、无人机、航天器）进行建模、仿真与验证。核心机制：智能体由 Python 连续动力学函数与带 if 分支的决策逻辑描述，库将其转为混合系统并计算每个决策分支的可达集；以 assert 语句表达的安全需求在可达集上检查。提供 DryVR、mixed-monotone、NeuReach、star sets 四种可达性引擎，支持传感器程序对噪声观测计算可靠界，可用 Ray 并行并做增量验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | NCSA |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- simulate/verify 两个入口：单条轨迹仿真与分支化可达集验证树
- 四种可达性引擎（DryVR/mixed-monotone/NeuReach/star sets）以配置项切换
- 传感器程序：对含三角函数/分段函数的观测模型自动计算可靠界（CROWN+区间算术+Z3）
- 支持 Ray 并行验证与决策逻辑变更后的增量验证

## 适用场景

- 验证变道、AEB、路口通行等自动驾驶决策逻辑的安全性
- 复现 ARCH-COMP 混合系统验证基准
- 对含神经网络控制器的四旋翼做可达集分析
- 航天器交会对接场景的角度_only 导航验证

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: Verse is a library for modeling, simulating and verifying scenarios in which several decision-making agents
> L28: * **Simulation and verification.** `scenario.simulate(T, dt)` returns one execution; `scenario.verify(T, dt)` retur
> L30: * **Reachability engines.** DryVR (sampled simulations with bloating; the default), mixed-monotone decomposition fo

## 星数曲线

```mermaid
xychart-beta
    title "AutoVerse-ai/Verse-library 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-03", "2026-12-12"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-11-13 39 → 2026-12-12 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e58c245a69ec` · [字段定义](../../DATASET.md)*
