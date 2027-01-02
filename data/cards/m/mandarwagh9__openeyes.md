# mandarwagh9/openeyes

⭐ 102 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/mandarwagh9/openeyes) · [官网](https://www.openeyes.cc/) · 个人维护

**面向边缘设备的机器人视觉框架，实现检测跟踪跟随**

开源机器人视觉框架，目标平台为 NVIDIA Jetson、Raspberry Pi 5 + AI HAT、Intel NPU 与 Hailo。处理链路为相机→检测→跟踪→深度→控制，集成 YOLOv10n/YOLO11n 检测、MediaPipe 人脸/手势/姿态、MiDaS 与 Depth Anything 深度估计、ByteTrack 跟踪与人物跟随，并通过 ROS2 发布 10+ 个 JSON 话题。提供 DeepStream 硬件加速管线、TensorRT/INT8 优化脚本与 Docker 部署，附性能基准测试工具。以 Python 包形式通过 git clone + pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DeepStream 硬件加速管线，Jetson 上 30-40 FPS（自报数据）
- 集成 YOLO 检测、MediaPipe 人脸/手势/姿态、MiDaS/Depth Anything 深度估计
- ROS2 全集成，发布 10+ 个 JSON 话题
- 提供 TensorRT 优化脚本与 Docker 部署

## 适用场景

- 让机器人在边缘设备上实时检测、跟踪并跟随人物
- 为 ROS2 机器人系统提供视觉感知话题输出
- 在 Jetson 等硬件上部署硬件加速的视觉管线

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L13: OpenEyes is an open-source robot vision framework for edge devices. It runs on **NVIDIA Jetson**, **Raspberry Pi + 
> L32: |🔍 **Object Detection**|YOLOv10n with TensorRT (80+ classes)|
> L38: |🚶 **Person Following**|Autonomous person tracking|

## 星数曲线

```mermaid
xychart-beta
    title "mandarwagh9/openeyes 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-28", "2027-01-02"]
    y-axis "stars" 100 --> 103
    line [101, 102, 102]
```

2026-12-04 101 → 2027-01-02 102（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6d03328bfd6f` · [字段定义](../../DATASET.md)*
