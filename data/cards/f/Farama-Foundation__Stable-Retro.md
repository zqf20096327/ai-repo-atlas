# Farama-Foundation/Stable-Retro

⭐ 1,045 · C++ · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Farama-Foundation/Stable-Retro) · [官网](https://stable-retro.farama.org/) · 组织维护

**为强化学习研究者提供复古游戏 Gymnasium 环境**

gym-retro 的维护分支，将经典电子游戏转换为 Gymnasium 强化学习环境，在原项目基础上增加游戏、模拟器核心与支持平台。覆盖 Atari 2600 到 Dreamcast 等 17 类模拟系统，集成超 1000 个游戏；每个游戏集成包含内存变量位置、基于变量的奖励函数、回合结束条件、关卡存档状态与 ROM 哈希。提供集成工具用于添加新游戏；ROM 不随项目分发，需用户自备并通过脚本导入，部分平台需另配 BIOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将复古游戏转为 Gymnasium 环境，支持 Python 3.11–3.14
- 17 类模拟系统、超 1000 个游戏集成
- 每个游戏集成含奖励函数、回合结束条件与存档状态定义
- 提供游戏集成工具与 Linux/macOS 构建文档

## 适用场景

- 在复古游戏环境上训练和评测强化学习算法
- 为未被收录的游戏自行集成新环境
- 在 PPO 等示例基础上搭建自己的训练流程

## 场景标签

`强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: A fork of gym-retro ('lets you turn classic video games into Gymnasium environments for reinforcement learning') wit
> L40: Currently over 1000 games are integrated including:

## 星数曲线

```mermaid
xychart-beta
    title "Farama-Foundation/Stable-Retro 星数(近 16 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1039 --> 1106
    line [1100, 1101, 1067, 1057, 1053, 1052, 1050, 1051, 1047, 1045, 1046, 1045, 1046, 1045, 1044, 1045]
```

2026-11-17 1,100 → 2026-12-16 1,045（-55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `2791912b18c1` · [字段定义](../../DATASET.md)*
