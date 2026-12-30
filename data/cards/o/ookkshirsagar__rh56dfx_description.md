# ookkshirsagar/rh56dfx_description

⭐ 17 · Python · MIT · 推送 2026-11-11 · [GitHub](https://github.com/ookkshirsagar/rh56dfx_description) · 个人维护

**为 RH56DFX 六自由度灵巧手提供 ROS 2 URDF 模型描述包**

面向 ROS 2 Jazzy 的 Inspire Robotics RH56DFX 灵巧手 URDF/xacro 描述包，由开发者独立编写（硬件由 Inspire Robotics 制造）。提供左右手两个变体的 mesh 几何、关节限位、mimic 关节（单驱动器带动多联动指节）、RViz 可视化配置、xacro 宏以便嵌入其他机器人 URDF，并附带 ros2_control JointTrajectoryController 配置。仅 8 个关节需独立控制，其余由 mimic 关节自动驱动。依赖需通过 apt 安装 ROS 2 相关包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持左右手两个变体与完整 mesh 几何
- xacro 宏可将灵巧手嵌入任意机器人/机械臂 URDF
- 预置 ros2_control 控制器配置与 RViz 可视化配置
- mimic 关节使 8 个独立控制关节驱动全部 14 个关节

## 适用场景

- 在 RViz 中可视化并手动调试灵巧手关节
- 将灵巧手集成到人形机器人或机械臂的 URDF 中
- 为抓取规划与仿真提供机器人模型描述

## 场景标签

 · 领域:机器人/仿真建模

## 证据(README 行号)

> L11: A ROS 2 URDF/xacro description package for the **Inspire Robotics RH56DFX** 6-DOF dexterous robotic hand. Supports 
> L31: - Control it with ros2_control JointTrajectoryController
> L50: |ros2_control|—|

## 星数曲线

```mermaid
xychart-beta
    title "ookkshirsagar/rh56dfx_description 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-18", "2026-12-30"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-01 16 → 2026-12-30 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `f38862321acc` · [字段定义](../../DATASET.md)*
