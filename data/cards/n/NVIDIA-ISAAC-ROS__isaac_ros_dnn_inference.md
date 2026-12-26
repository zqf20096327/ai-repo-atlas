# NVIDIA-ISAAC-ROS/isaac_ros_dnn_inference

⭐ 144 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_dnn_inference) · [官网](https://developer.nvidia.com/isaac-ros-gems) · 组织维护

**机器人应用的 ROS 2 DNN 推理加速包**

NVIDIA Isaac ROS 的一组 ROS 2 包，用于在机器人应用中执行 DNN 推理：内置 TensorRT 与 Triton 两类推理节点，配合 DNN encoder/decoder 节点完成图像到 Tensor 的前处理与输出到检测框/分割掩码的后处理。支持 Jetson 与带 CUDA GPU 的 x86_64 平台，利用 rosidl::Buffer 减少 CPU 与加速器之间的数据拷贝。README 未含安装命令，使用指引指向 Isaac ROS 文档站。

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

- 提供 TensorRT 与 Triton 两种 DNN 推理 ROS 节点
- DNN encoder/decoder 节点支持图像检测框与分割输出
- 基于 rosidl::Buffer 的 CUDA 缓冲区后端减少 CPU/加速器间拷贝
- README 给出多款 Jetson/DGX/RTX 平台的推理性能表

## 适用场景

- 在 ROS 2 机器人流水线中接入预训练 DNN 做目标检测
- 在 Jetson 设备上运行分割/检测感知模型
- 需要更换 ONNX/TF/PyTorch 等推理后端时使用 Triton 节点

## 场景标签

`目标检测` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L15: Isaac ROS DNN Inference contains ROS 2 packages for performing DNN
> L32: TensorRT and Triton are two separate ROS nodes to perform DNN inference.

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-ISAAC-ROS/isaac_ros_dnn_inference 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 142 --> 145
    line [143, 144, 144]
```

2026-11-27 143 → 2026-12-26 144（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a15b11301800` · [字段定义](../../DATASET.md)*
