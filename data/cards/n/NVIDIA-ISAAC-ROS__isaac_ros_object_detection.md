# NVIDIA-ISAAC-ROS/isaac_ros_object_detection

⭐ 208 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_object_detection) · [官网](https://developer.nvidia.com/isaac-ros-gems) · 组织维护

**面向机器人开发者的 GPU 加速 ROS 2 目标检测包**

包含多个 ROS 2 包（isaac_ros_rtdetr、isaac_ros_detectnet、isaac_ros_yolov8、isaac_ros_grounding_dino），在 GPU 上以对应架构的深度学习模型对输入图像执行目标检测，输出带类别信息的检测框数组，供感知功能使用。配套 isaac_ros_dnn_image_encoder 将图像预处理为张量，并利用 ROS 2 Lyrical 的 rosidl::Buffer 与 CUDA 缓冲后端减少 CPU 与加速器之间的数据拷贝。使用需自行提供相应架构的已训练模型；README 指出降低输入分辨率可能影响检出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个检测模型包：RT-DETR、DetectNet、YOLOv8、Grounding DINO
- rosidl::Buffer 与 CUDA 缓冲后端减少 CPU/加速器间数据拷贝
- 公开多款 NVIDIA 硬件平台的帧率与时延性能数据

## 适用场景

- 在 ROS 2 机器人感知管线中接入图像目标检测
- 在 Jetson 或 x86 + RTX 平台上部署检测模型推理
- 为图像分割不适合的 2D 物体定位任务提供检测方案

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L10: Isaac ROS Object Detection contains ROS 2 packages to perform object
> L14: is performed by a GPU-accelerated model of the appropriate architecture:
> L26: Each Isaac ROS Object Detection package is used in a graph of nodes to provide a

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-ISAAC-ROS/isaac_ros_object_detection 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-25", "2026-12-26"]
    y-axis "stars" 204 --> 209
    line [205, 207, 208, 208]
```

2026-11-27 205 → 2026-12-26 208（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3adf14c5b404` · [字段定义](../../DATASET.md)*
