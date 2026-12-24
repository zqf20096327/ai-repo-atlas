# Farama-Foundation/Stable-Retro

⭐ 1,045 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Farama-Foundation/Stable-Retro) · [官网](https://stable-retro.farama.org/) · 组织维护

**为强化学习研究者将复古游戏转为 Gymnasium 环境的库**

gym-retro 的维护分支：将经典电子游戏封装为 Gymnasium 强化学习环境，支持 14 类模拟系统（Atari 2600 至 Dreamcast），集成超过 1000 款游戏。每个游戏整合文件定义内存变量位置、基于变量的奖励函数、回合结束条件与存档状态。提供游戏整合工具供用户添加新 ROM，内置导入脚本按校验和导入 ROM；自带 Airstriker ROM 及 Stable-Baselines3 的 PPO 训练示例。ROM 本体不随库分发，需用户自行获取；部分平台需额外提供 BIOS。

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

- 支持 14 类复古游戏系统的模拟，集成超 1000 款游戏
- 每个整合定义奖励函数、回合结束条件与内存变量映射
- 提供游戏整合工具与 ROM 导入脚本以添加新游戏
- 内置 PPO 训练示例，可保存模型并回放观看

## 适用场景

- 在复古游戏环境上训练强化学习智能体
- 将自己拥有的 ROM 整合为 RL 训练环境
- 用训练好的模型在模拟器中回放对局

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L9: A fork of gym-retro ('lets you turn classic video games into Gymnasium environments for reinforcement learning') wit
> L42: Currently over 1000 games are integrated including:

## 星数曲线

```mermaid
xychart-beta
    title "Farama-Foundation/Stable-Retro 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 1043 --> 1054
    line [1053, 1052, 1050, 1051, 1047, 1045, 1046, 1045, 1046, 1045, 1044, 1045, 1046, 1045, 1045]
```

2026-11-25 1,053 → 2026-12-24 1,045（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1a210ad26ce6` · [字段定义](../../DATASET.md)*
