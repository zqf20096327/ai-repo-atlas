# Shaadalam9/rl_ship_controller

⭐ 14 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Shaadalam9/rl_ship_controller) · [官网](https://doi.org/10.1016/j.oceaneng.2023.113937) · 组织维护

**用 DQN 训练 ASV 船舶舵角控制器实现航迹跟踪**

IIT Madras 海洋工程系 MAV 实验室发布的科研代码：以 KRISO 集装箱船（KCS）为对象，基于 3-DOF MMG 动力学模型，用 Deep Q-Network 强化学习训练智能体控制舵角实现路径跟踪，支持静水与风干扰两种场景，并提供回转与 Z 形操纵仿真验证模型精度。代码通过 Docker 容器运行以保证可移植性，环境在 environment.py 中定义，训练超参数可配置，支持单次与批量顺序训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DQN 智能体控制 KCS 船舵角实现航路点跟踪
- 基于 3-DOF MMG 模型的船舶动力学仿真（静水与风）
- Docker 容器化运行，源码目录实时挂载
- 支持单次训练、批量顺序训练与多轨迹测试脚本

## 适用场景

- 复现论文中的船舶路径跟随强化学习实验
- 修改 environment.py 研究不同动力学与风场下的控制
- 批量运行多组超参数的训练实验

## 场景标签

`科研工具` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L3: Achieves path following of an autonomous surface vessel (ASV) with a Deep Q-Network (DQN) agent. This code uses rein
> L100: ```environment.py``` has the python environment description for the path following of KCS. Edit this file to modif
> L123: This project is currently maintained by Marine Autonomous Vessels (MAV) Laboratory within the department of Ocean 

## 星数曲线

```mermaid
xychart-beta
    title "Shaadalam9/rl_ship_controller 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-12", "2026-12-16"]
    y-axis "stars" 13 --> 16
    line [15, 14, 14]
```

2026-12-05 15 → 2026-12-16 14（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `16e6a8b8a605` · [字段定义](../../DATASET.md)*
