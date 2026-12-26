# Robo-Matrix/RoboMatrix

⭐ 110 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Robo-Matrix/RoboMatrix) · [官网](https://robo-matrix.github.io/) · 组织维护 · 中文 README

**基于 RoboMaster 机器人的技能分层机器人任务规划与执行框架**

RoboMatrix 论文的官方实现：以技能为中心的分层框架，用于开放世界中可扩展的机器人任务规划与执行。当前开源内容包括基于 ROS2（Ubuntu 20.04 Foxy，兼容 22.04 Humble）的数据采集流程、1,500 条人工标注演示视频的 SFT 数据集与 3D 打印相机支架零件；依赖 DJI RoboMaster EP/S1 机器人与 BEITONG 手柄遥操作。VLA 技能模型代码与权重、Docker 打包及射击任务代码尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 发布 1,500 条人工标注演示视频的 SFT 数据集
- 基于 ROS2 的机器人数据采集流程（手柄遥操作录制）
- 以 DJI RoboMaster EP/S1 为硬件平台，含 3D 打印相机支架设计
- 集成 Grounding-DINO-1.5-API

## 适用场景

- 在 RoboMaster EP/S1 机器人上采集机器人操作演示数据
- 复现 RoboMatrix 论文的数据采集与数据集构建
- 基于 ROS2 搭建机器人任务执行工作区

## 场景标签

 · 领域:机器人/具身智能

## 证据(README 行号)

> L5: # RoboMatrix: A Skill-centric Hierarchical Framework for Scalable Robot Task Planning and Execution in Open-World
> L22: We use robots from DJI’s **RoboMaster** series as the hardware platform, including the Engineering Robot (EP) and
> L30: We developed RoboMatrix using the ROS2 framework on Ubuntu 20.04. You can follow the official installation guidance

## 星数曲线

```mermaid
xychart-beta
    title "Robo-Matrix/RoboMatrix 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-26"]
    y-axis "stars" 109 --> 111
    line [110, 110]
```

2026-12-18 110 → 2026-12-26 110（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `018e1f9896fe` · [字段定义](../../DATASET.md)*
