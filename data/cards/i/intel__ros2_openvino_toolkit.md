# intel/ros2_openvino_toolkit

⭐ 190 · C++ · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/intel/ros2_openvino_toolkit) · [官网](https://developer.robotics.intel.com) · 组织维护

**在 Intel 硬件上为 ROS 2 部署 OpenVINO 视觉推理的工具集**

将 Intel OpenVINO Toolkit 集成到 ROS 2 的工具与库集合，用于在 Intel CPU、GPU 和 NPU 上部署深度学习模型做计算机视觉推理。核心机制：YAML 配置文件定义推理管线（pipeline），由参数管理器与管线管理器负责生命周期与资源配置；输入支持 USB 相机、ROS 图像话题、图像/视频文件、RTSP 流等；推理结果以 ROS Topic、service、RViz 等形式发布。提供 Debian 包、Docker 与多 ROS 2 发行版分支；仅测试 Ubuntu，需 Intel 处理器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持目标/人脸检测、年龄性别与情绪识别、分割、关键点、深度估计、行人重识别等 15 类感知任务
- 同一模型经通用 API 运行于 Intel CPU、集成/独立 Arc GPU 与 Core Ultra NPU，AUTO/HETERO 虚拟设备可自动分配
- YAML 配置驱动的管线机制，多输入源（USB 相机/ROS 话题/文件/RTSP）
- 提供 Debian 包发布与多 ROS 2 发行版（Humble/Jazzy/Lyrical）维护分支

## 适用场景

- 在 Intel 边缘设备上为机器人部署视觉感知推理
- 通过 ROS 2 话题获取人脸、车辆、行人等检测结果
- 用 YAML 配置快速搭建多模型串联的视觉推理管线

## 场景标签

`人脸识别` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Deep learning inference for ROS 2 with Intel® OpenVINO™ on Intel CPU, GPU and NPU**
> L73: - **Intel® OpenVINO™ toolkit** provides a ROS-adapted runtime framework of neural network which quickly deploys app

## 星数曲线

```mermaid
xychart-beta
    title "intel/ros2_openvino_toolkit 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-15", "2026-11-28", "2026-12-11"]
    y-axis "stars" 187 --> 191
    line [188, 189, 190, 190]
```

2026-11-12 188 → 2026-12-11 190（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8f1076818df7` · [字段定义](../../DATASET.md)*
