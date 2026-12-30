# ValerioSpagnoli/Monocular-Visual-Inertial-MSCKF

⭐ 22 · Python · GPL-3.0 · 推送 2026-11-22 · [GitHub](https://github.com/ValerioSpagnoli/Monocular-Visual-Inertial-MSCKF) · 个人维护

**单目视觉-惯性里程计 MSCKF 实现，实时位姿估计**

硕士论文项目：实现并评估用于单目视觉-惯性里程计（VIO）的多状态约束卡尔曼滤波（MSCKF），通过 EKF 框架融合单目相机与 IMU 测量进行实时位姿估计。相比传统滤波方法不在状态向量中存储 3D 特征位置，而是在多个相机位姿间构建约束以保持计算效率。集成了基于 CNN 的 XFeat 库做特征提取与匹配，并加入对极几何精化步骤剔除误匹配。以 Python 实现，使用 Pixi 管理依赖，支持 TartanAir 与 Pering Laboratory 数据集，结果可保存并通过 Rerun 记录图像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MSCKF/EKF 框架融合单目相机与 IMU 测量的实时位姿估计
- XFeat（CNN 架构）特征提取与匹配
- 对极几何精化数据关联，剔除误匹配
- 逆深度参数化（IDP）处理低视差特征

## 适用场景

- 机器人导航中的实时位姿估计
- 搜索救援场景的定位
- 增强现实应用的定位方案
- MSCKF/VIO 算法的复现与研究

## 场景标签

 · 领域:机器人/SLAM

## 证据(README 行号)

> L8: This project implements and evaluates a Multi-State Constraint Kalman Filter (MSCKF) for monocular Visual-Inertial O
> L14: * **XFeat Integration**: The XFeat library, a Convolutional Neural Network (CNN)-based architecture, is used for fe

## 星数曲线

```mermaid
xychart-beta
    title "ValerioSpagnoli/Monocular-Visual-Inertial-MSCKF 星数(近 5 点)"
    x-axis ["2026-10-18", "2026-12-14", "2026-12-22", "2026-12-28", "2026-12-30"]
    y-axis "stars" 18 --> 23
    line [19, 20, 21, 22, 22]
```

2026-10-18 19 → 2026-12-30 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `1e563c130518` · [字段定义](../../DATASET.md)*
