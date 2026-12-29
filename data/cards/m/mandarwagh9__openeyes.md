# mandarwagh9/openeyes

⭐ 102 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/mandarwagh9/openeyes) · [官网](https://www.openeyes.cc/) · 个人维护

**面向边缘设备的开源机器人视觉框架，实时检测跟踪跟随人**

OpenEyes 是面向边缘设备的机器人视觉框架，覆盖摄像头输入到检测、跟踪、深度估计、控制输出的完整管线。默认使用 YOLOv10n + TensorRT 做目标检测，集成 MediaPipe 的人脸/手势/姿态模型、MiDaS 与 Depth Anything 深度模型、ByteTrack 跟踪，并支持 DeepStream 硬件加速管线、ROS2 十余个话题发布与 Docker 部署。README 以 Jetson Orin Nano 为主目标，另支持树莓派 AI HAT、Intel NPU 与 Hailo 平台，附性能基准与 CLI 参数。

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

- 检测/人脸/手势/姿态/深度/跟踪/跟随的完整视觉管线
- DeepStream + TensorRT 硬件加速管线（README 称 Jetson 上 30-40 FPS）
- ROS2 集成，发布 10+ 个视觉话题
- Docker 容器化部署与 Jetson 性能优化脚本

## 适用场景

- 给机器人加上实时人体检测与跟踪能力
- 在 Jetson/树莓派等边缘设备上运行视觉管线
- 通过 ROS2 话题向机器人系统提供检测结果与深度信息

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L13: OpenEyes is an open-source robot vision framework for edge devices. It runs on **NVIDIA Jetson**, **Raspberry Pi + 
> L18: Camera → Detection → Tracking → Depth → Control
> L39: |📡 **ROS2**|Full integration with 10+ topics|

## 星数曲线

```mermaid
xychart-beta
    title "mandarwagh9/openeyes 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-28", "2026-12-29"]
    y-axis "stars" 100 --> 103
    line [101, 102, 102]
```

2026-11-30 101 → 2026-12-29 102（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `406205a32494` · [字段定义](../../DATASET.md)*
