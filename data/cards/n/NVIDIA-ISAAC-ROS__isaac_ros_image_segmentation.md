# NVIDIA-ISAAC-ROS/isaac_ros_image_segmentation

⭐ 129 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_image_segmentation) · 组织维护

**为 ROS 2 开发者提供 GPU 加速的语义图像分割推理包**

Isaac ROS Image Segmentation 提供 ROS 2 软件包，对输入图像逐像素做类别预测，通过在 DNN 模型上运行 GPU 加速推理实现；输出可用于 2D 空间理解或与深度信息融合定位 3D 场景中的物体。包含 U-NET、Segformer、Segment Anything/2 四类模型架构，并利用 ROS 2 Lyrical 的 rosidl::Buffer 减少载荷在 CPU 与加速器内存间的拷贝；README 给出多款 NVIDIA 平台的帧率数据，安装与使用说明在 Isaac ROS 文档站。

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

- 提供 U-NET、Segformer、Segment Anything/2 四个分割模型包
- GPU 加速 DNN 推理，逐像素语义分割
- rosidl::Buffer CUDA 后端减少 CPU/加速器间拷贝
- README 给出 AGX Thor/Orin、DGX Spark、x86+RTX 等平台的性能数据

## 适用场景

- 在 Jetson/RTX 平台上为机器人视觉管线添加语义分割
- 用 Segment Anything 按提示分割图像对象或跟踪视频中的对象
- 将分割结果与深度信息融合以定位 3D 场景中的物体

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L10: Isaac ROS Image Segmentation contains ROS packages for semantic image segmentation.
> L13: at the pixel level by running GPU-accelerated inference on a DNN model.

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-ISAAC-ROS/isaac_ros_image_segmentation 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 127 --> 130
    line [128, 129, 129]
```

2026-11-27 128 → 2026-12-26 129（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d7d360f3ffb2` · [字段定义](../../DATASET.md)*
