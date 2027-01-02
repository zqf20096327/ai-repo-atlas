# caesuric/mountain-goap

⭐ 130 · C# · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/caesuric/mountain-goap) · 个人维护

**C# 游戏开发的 GOAP 行为规划 AI 库**

面向游戏的通用 GOAP（目标导向行动规划）C# 库，用于构建游戏 AI 代理：代理通过 A* 在动作序列上规划路径以达成目标。支持组合优于继承的回调式构建、多加权目标与效用择优，提供 Extreme/Comparative/HighestScore 三类目标、前置/后置条件、传感器、排列选择器、状态 mutator 与事件、日志等机制。支持直接引用 DLL、Unity 拖入、NuGet 包安装或直接复制源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回调组合式代理构建，支持多加权目标的效用择优
- ExtremeGoal/ComparativeGoal/HighestScoreGoal 三类数值目标
- 传感器、排列选择器、状态 mutator 与代理/动作/传感器事件
- 提供 DLL 分发、Unity 集成、NuGet 包与源码复制四种安装方式

## 适用场景

- 为 Unity 或自研引擎的 NPC 添加目标驱动的行为规划
- 回合制游戏中让代理每回合执行规划动作
- 用加权多目标实现 NPC 在多个动机间的效用权衡

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Generic C# GOAP (Goal Oriented Action Planning) library for creating AI agents to be used in games. GOAP is a type o
> L7: Mountain GOAP favors composition over inheritance, allowing you to create agents from a series of callbacks. In addi

## 星数曲线

```mermaid
xychart-beta
    title "caesuric/mountain-goap 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 128 --> 131
    line [129, 130, 130]
```

2026-12-30 129 → 2027-01-02 130（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2425667c8181` · [字段定义](../../DATASET.md)*
