# Farama-Foundation/Stable-Retro

⭐ 1,046 · C++ · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Farama-Foundation/Stable-Retro) · [官网](https://stable-retro.farama.org/) · 组织维护

**将千余款复古游戏转为 Gymnasium 强化学习环境的库**

gym-retro 的维护分支，为强化学习研究提供复古游戏模拟环境：集成 Atari 2600、NES/SNES、N64、Gameboy、Sega 系列等 14 类模拟器核心，内置 1000+ 游戏的环境集成（含内存变量、奖励函数、回合结束条件、存档点定义）。提供 pip 安装、内置 PPO 训练示例（基于 Stable-Baselines3）、新游戏整合工具与 ROM 导入脚本。ROM 与部分平台 BIOS 不随库分发，需用户自行获取；Dreamcast 硬件渲染仅支持 Linux。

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

- 14 类模拟系统、1000+ 游戏环境集成
- 每个集成含内存变量、奖励函数与回合结束条件定义
- 内置 Airstriker ROM 与 PPO 训练示例
- 提供新游戏整合工具与 ROM 导入脚本

## 适用场景

- 在复古游戏环境上训练和评测强化学习智能体
- 为未被收录的游戏添加自己的环境集成
- 运行训练好的模型回放并评估回报均值/标准差

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L9: A fork of gym-retro ('lets you turn classic video games into Gymnasium environments for reinforcement learning') wit
> L40: Currently over 1000 games are integrated including:
> L107: Each game integration has files listing memory locations for in-game variables, reward functions based on those va

## 星数曲线

```mermaid
xychart-beta
    title "Farama-Foundation/Stable-Retro 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1039 --> 1106
    line [1100, 1101, 1067, 1057, 1053, 1052, 1050, 1051, 1047, 1045, 1046, 1045, 1046, 1045, 1044, 1045, 1045]
```

2026-11-18 1,100 → 2026-12-17 1,045（-55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4be73495d0cb` · [字段定义](../../DATASET.md)*
