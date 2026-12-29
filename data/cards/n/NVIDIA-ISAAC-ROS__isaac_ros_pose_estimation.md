# NVIDIA-ISAAC-ROS/isaac_ros_pose_estimation

⭐ 529 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_pose_estimation) · [官网](https://developer.nvidia.com/isaac-ros-gems) · 组织维护

**为机器人开发者提供 GPU 加速的 3D 物体位姿估计 ROS 2 包**

NVIDIA Isaac ROS 下的三个 ROS 2 包集合，通过 GPU 加速的 DNN 推理预测物体 3D 位姿：isaac_ros_foundationpose 基于 FoundationPose 预训练模型，支持无需微调的新物体位姿估计与跟踪；isaac_ros_dope 需要针对目标物体训练的 DOPE 预训练模型；isaac_ros_centerpose 在已知物体类别上做检测并回归 6-DoF 位姿。推理依赖 Isaac ROS DNN Inference 提供的 Triton/TensorRT，预处理依赖 DNN Image Encoder。安装与使用需参考 Isaac ROS 官方文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个 ROS 2 包支持物体 3D 位姿估计，覆盖预训练模型推理
- FoundationPose 支持无需微调的新物体位姿估计与跟踪（Jetson Thor 上跟踪超 120 FPS）
- CenterPose 对已知物体类别输出检测、2D 关键点与 6-DoF 位姿
- 提供 AGX Thor/AGX Orin/DGX Spark/x86+RTX 等多平台性能数据

## 适用场景

- 机器人抓取与操作前估计目标物体的 3D 位姿
- 为导航系统提供融合深度信息后的物体距离感知
- 在 Jetson 平台上部署加速的位姿估计推理流水线

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L10: three ROS 2 packages to predict the pose of an object. Refer the following table to see the differences of them:
> L18: Those packages use GPU acceleration for DNN inference to
> L76: Packages in this repository rely on accelerated DNN model inference

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-ISAAC-ROS/isaac_ros_pose_estimation 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-12", "2026-12-14", "2026-12-20", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 521 --> 530
    line [522, 524, 523, 524, 525, 526, 527, 529, 529]
```

2026-11-30 522 → 2026-12-29 529（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0c8499dd4831` · [字段定义](../../DATASET.md)*
