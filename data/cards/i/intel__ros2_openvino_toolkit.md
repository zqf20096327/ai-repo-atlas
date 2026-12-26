# intel/ros2_openvino_toolkit

⭐ 192 · C++ · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/intel/ros2_openvino_toolkit) · [官网](https://developer.robotics.intel.com) · 组织维护

**机器人开发者：在 ROS 2 中用 OpenVINO 在 Intel 硬件上部署视觉推理**

将 Intel OpenVINO Toolkit 集成到 ROS 2 的工具与库集合：通过 YAML 配置文件定义推理管线，读取相机、ROS 图像话题、视频/图像文件或 RTSP 流等输入，输出检测结果到 ROS 2 Topic/Service。支持的感知任务包括目标检测、人脸检测、年龄性别/情绪识别、语义与实例分割、关键点检测、OCR、深度估计、行人重识别等。模型经 OpenVINO IR 格式加载，可运行于 Intel CPU、集成/独立 GPU 及 Core Ultra 的 NPU，提供 AUTO/HETERO 设备调度；按 ROS 2 发行版（Humble/Jazzy/Lyrical）分分支维护并提供 Debian 包。仅测试 Ubuntu。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 配置驱动的推理管线，结果发布为 ROS 2 Topic/Service
- 同一模型运行于 Intel CPU/GPU/NPU，支持 AUTO 与 HETERO 设备切分
- 覆盖检测、分割、OCR、深度估计、重识别等 16 类视觉推理任务
- 支持 PyTorch/TensorFlow/ONNX/PaddlePaddle 模型转换为 OpenVINO IR 并量化为 FP16/INT8

## 适用场景

- 在 Intel 边缘设备上为机器人部署视觉感知管线
- 用 YAML 快速搭建相机输入到检测/识别结果的推理流程
- 在 Core Ultra NPU 上加速 ROS 2 视觉工作负载

## 场景标签

`人脸识别` `目标检测` `OCR` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L10: ROS 2 OpenVINO Toolkit: camera inputs, a YAML pipeline and OpenVINO on Intel CPU, GPU or NPU, published as ROS 2 to
> L76: - **Intel® OpenVINO™ toolkit** provides a ROS-adapted runtime framework of neural network which quickly deploys app

## 星数曲线

```mermaid
xychart-beta
    title "intel/ros2_openvino_toolkit 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-16", "2026-12-26"]
    y-axis "stars" 188 --> 193
    line [189, 190, 191, 192]
```

2026-11-27 189 → 2026-12-26 192（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `91b854fedb4d` · [字段定义](../../DATASET.md)*
