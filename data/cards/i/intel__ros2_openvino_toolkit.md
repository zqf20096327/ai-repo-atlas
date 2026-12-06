# intel/ros2_openvino_toolkit

⭐ 190 · C++ · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/intel/ros2_openvino_toolkit) · [官网](https://developer.robotics.intel.com) · 组织维护

**在 Intel 硬件上为 ROS 2 集成 OpenVINO 推理工具集**

该仓库提供一组工具与库，将 Intel OpenVINO Toolkit 集成到 ROS 2，面向在 Intel CPU/GPU/NPU 上部署计算机视觉深度学习模型的机器人开发者。核心机制是 YAML 配置驱动的推理流水线：参数管理器解析配置，pipeline 管理器做生命周期控制；输入支持 USB 相机、RealSense 话题、ROS 图像话题、图片/视频文件、RTSP 流；推理结果以 ROS topic/service、RViz 或 OpenCV 窗口输出。模型来自 OpenVINO IR，可由 PyTorch/TensorFlow/ONNX/PaddlePaddle 转换，支持 FP16 压缩与 INT8 量化。按 ROS 2 发行版分维护分支，提供 Debian 包与 Docker 途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持目标/人脸检测、年龄性别与情绪识别、姿态与关键点估计、语义/实例分割、深度估计等 14 类感知任务
- YAML 配置驱动的流水线框架，支持多流水线生命周期与资源共享管理
- 支持多种输入源（USB 相机、RealSense、ROS 图像话题、视频文件、RTSP）
- 针对 Intel Core Ultra 提供 NPU 硬件加速，模型支持 FP16/INT8 量化

## 适用场景

- 在 Intel 硬件的机器人上部署视觉感知推理流水线
- 用 ROS 2 话题接入相机流并发布检测/分割结果
- 在边缘设备上做目标检测与行人重识别

## 场景标签

`推理引擎` `目标检测` `人脸识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L10: ROS 2 OpenVINO Toolkit: camera inputs, a YAML pipeline and OpenVINO on Intel CPU, GPU or NPU, published as ROS 2 to
> L81: - **ROS OpenVINO Runtime Framework** is the main body of this repo. It provides key logic implementation for pipeli
> L73: - **Intel® OpenVINO™ toolkit** provides a ROS-adapted runtime framework of neural network which quickly deploys app

## 星数曲线

```mermaid
xychart-beta
    title "intel/ros2_openvino_toolkit 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-28", "2026-12-06"]
    y-axis "stars" 186 --> 191
    line [188, 187, 188, 189, 190, 190]
```

2026-11-02 188 → 2026-12-06 190（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `46f016ee3f95` · [字段定义](../../DATASET.md)*
