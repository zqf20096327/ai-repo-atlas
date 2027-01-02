# Source-Robotics/PAR6-Collaborative-Robot-Arm

⭐ 44 · G-code · CERN-OHL-S-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Source-Robotics/PAR6-Collaborative-Robot-Arm) · [官网](https://docs.source-robotics.com/par6/) · 组织维护

**面向科研与教育的开源 3D 打印协作机械臂**

PAR6 是一个 3D 打印的开源 6 轴协作机械臂平台，面向研究、教育与物理 AI 的快速原型开发。仓库提供全部打印件 STL/3MF、BOM、装配手册、线缆图、URDF 与 MuJoCo 模型，配合 RCB 控制盒（内置 Raspberry Pi 5 与 STEPFOC 闭环步进驱动）及 RCB-Runtime 软件（Python 客户端与 dashboard）运行。当前处于 beta 阶段，文件与代码可能变动；涉及危险电压，需阅读安全声明。许可为 CERN-OHL-S-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | CERN-OHL-S-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 6 轴步进电机 + STEPFOC 闭环驱动 + Raspberry Pi 5 控制盒
- 提供 URDF 与 MuJoCo 仿真模型，支持 6 种末端配置
- 完整开源硬件资料：STL/3MF 打印件、BOM、装配手册与线缆图
- 支持遥操作、模仿学习与 VLA 数据采集工作流

## 适用场景

- 搭建物理 AI 实验平台，采集机器人演示数据集
- 教学中从 3D 打印到组装完整复现一台机械臂
- 用 MuJoCo 仿真验证后再部署到实体机械臂

## 场景标签

 · 领域:机器人/开源硬件

## 证据(README 行号)

> L24:  PAR6 is a 3D-printed collaborative robot arm platform designed for research, education, and rapid
> L34: - Embodied AI and physical AI experiments and validation
> L38: - VLA-style data collection for AI-native robotics

## 星数曲线

```mermaid
xychart-beta
    title "Source-Robotics/PAR6-Collaborative-Robot-Arm 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-15", "2027-01-02"]
    y-axis "stars" 41 --> 45
    line [42, 43, 44, 44]
```

2026-12-04 42 → 2027-01-02 44（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9123cd09c667` · [字段定义](../../DATASET.md)*
