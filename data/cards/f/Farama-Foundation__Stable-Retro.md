# Farama-Foundation/Stable-Retro

⭐ 1,046 · C++ · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Farama-Foundation/Stable-Retro) · [官网](https://stable-retro.farama.org/) · 组织维护

**为强化学习研究者把复古游戏转成 Gymnasium 环境**

Farama Foundation 维护的 gym-retro 分支，将经典电子游戏封装为 Gymnasium 强化学习环境。内置 16 类模拟器核心（Atari 2600、NES/SNES、GameBoy 系、Sega 系、N64、街机等），集成超过 1000 个游戏，通过内存变量、奖励函数与结束条件构成环境定义。提供游戏集成工具以添加新游戏，含基于 PPO 与 Stable-Baselines3 的训练示例。ROM 与部分平台 BIOS 不随库分发，需用户自行提供并按校验和导入。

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

- 集成 1000+ 复古游戏与 16 类模拟器核心的 Gymnasium 环境
- 每个游戏集成含内存映射、奖励函数与回合结束条件定义
- 提供游戏集成工具与 Integration UI 添加新游戏
- 附带 PPO + Stable-Baselines3 训练示例与 RetroArch 模型覆盖输入方案

## 适用场景

- 训练强化学习智能体玩复古游戏
- 为 RL 研究构建跨模拟器的标准环境基准
- 集成自制 ROM 集成文件扩充游戏环境

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L7: A fork of gym-retro ('lets you turn classic video games into Gymnasium environments for reinforcement learning') wit
> L38: Currently over 1000 games are integrated including:
> L113: Each game integration has files listing memory locations for in-game variables, reward functions based on those va

## 星数曲线

```mermaid
xychart-beta
    title "Farama-Foundation/Stable-Retro 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 1040 --> 1106
    line [1101, 1099, 1100, 1101, 1067, 1057, 1053, 1052, 1050, 1051, 1047, 1045, 1046, 1046]
```

2026-11-02 1,101 → 2026-12-05 1,046（-55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `98ffbb68569c` · [字段定义](../../DATASET.md)*
