# enactic/openarm

⭐ 3,755 · MDX · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/enactic/openarm) · [官网](https://openarm.dev) · 组织维护

**面向 physical AI 研究的开源 7DOF 人形机械臂**

OpenArm 是一个完全开源的 7 自由度人形机械臂硬件与软件项目，面向接触密集环境中的 physical AI 研究与部署，设计上考虑安全的人机交互，具有高反驱性与柔顺性。项目拆分为多个仓库：硬件 CAD/BOM、URDF 描述、CAN 电机控制、ROS2/MoveIt、MuJoCo 与 Isaac Lab 仿真、数据集格式（含 LeRobot 转换）、遥操作，以及基于 dora-rs 的数据采集与策略推理评测数据流。整双手系统定价 6,500 美元，另有标准化 OpenArm Cell 实验环境用于可复现研究。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 7DOF 开源人形臂，高反驱性与柔顺设计
- 覆盖硬件 CAD、电机控制、ROS2、MuJoCo/Isaac Lab 仿真与数据集格式的完整仓库矩阵
- 基于 dora-rs 的数据流架构，可切换真实机械臂与 MuJoCo、KER 与 VR
- 提供标准化 OpenArm Cell 环境支持全球可复现研究

## 适用场景

- 搭建双臂遥操作与模仿学习数据采集平台
- 在 MuJoCo/Isaac Lab 中训练并评测操作策略后迁移到真实机械臂
- 建设可复现的标准化 physical AI 实验环境

## 场景标签

 · 领域:机器人/物理AI研究

## 证据(README 行号)

> L3: **OpenArm** is an open-source 7DOF humanoid arm designed for physical AI research and deployment in contact-rich env
> L45: ### dora-rs: teleoperation, data collection, inference
> L47: The tutorial runs on dora-rs. Each `dora-openarm-*` repository is one node; a dataflow YAML wires nodes together an

## 星数曲线

```mermaid
xychart-beta
    title "enactic/openarm 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-08"]
    y-axis "stars" 3679 --> 3759
    line [3685, 3689, 3691, 3695, 3698, 3703, 3706, 3710, 3711, 3713, 3714, 3717, 3719, 3724, 3727, 3729, 3733, 3738, 3743, 3749, 3753, 3753]
```

2026-11-08 3,685 → 2026-12-08 3,753（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `378b28f73997` · [字段定义](../../DATASET.md)*
