# Farama-Foundation/Stable-Retro

⭐ 1,045 · C++ · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Farama-Foundation/Stable-Retro) · [官网](https://stable-retro.farama.org/) · 组织维护

**将复古游戏转为 Gymnasium 强化学习环境的库**

gym-retro 的延续分支，把经典游戏模拟器封装为 Gymnasium 环境，供强化学习训练与研究使用。支持 Atari、NES、SNES、N64、多代 Sega 主机等 15 类模拟系统，集成超过 1000 个游戏的内存变量、奖励函数与存档点配置。ROM 不随库分发，需用户自行获取并通过导入脚本按校验和引入；提供集成工具用于添加新游戏。附带 PPO 训练示例，配合 Stable-Baselines3 在内置的 Airstriker ROM 上运行。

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

- 15 类模拟系统，跨 Linux/Windows/macOS 平台
- 集成 1000+ 游戏的奖励函数、内存映射与结束条件
- 提供新游戏集成工具与导入脚本
- 内置 PPO 训练示例（16 并行环境）

## 适用场景

- 在复古游戏上训练和评测强化学习智能体
- 为自有 ROM 制作新的 RL 环境集成
- 作为游戏类 RL 基准用于论文实验

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L9: A fork of gym-retro ('lets you turn classic video games into Gymnasium environments for reinforcement learning') wit
> L40: Currently over 1000 games are integrated including:
> L78: ## Train a PPO agent on Airstriker

## 星数曲线

```mermaid
xychart-beta
    title "Farama-Foundation/Stable-Retro 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1043 --> 1054
    line [1053, 1052, 1050, 1051, 1047, 1045, 1046, 1045, 1046, 1045, 1044, 1045, 1046, 1045, 1045]
```

2026-11-24 1,053 → 2026-12-23 1,045（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `569b4496f34a` · [字段定义](../../DATASET.md)*
