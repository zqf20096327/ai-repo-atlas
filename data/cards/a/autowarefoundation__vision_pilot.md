# autowarefoundation/vision_pilot

⭐ 946 · C++ · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/autowarefoundation/vision_pilot) · [官网](https://autoware.org/) · 组织维护

**开源端到端 AI 驱动的 L2 ADAS 驾驶辅助栈**

由 Autoware Foundation 发布的 L2 级驾驶辅助（ADAS）开源软件栈，采用混合端到端 AI 架构：感知模型（AutoSpeed）与端到端模型（AutoSteer、AutoDrive）并行处理，支持 ACC、FCW、AEB、LKAS、LDW、ISA 及单车道免手扶高速 Autopilot。仅需单个前视单目摄像头（52–55° 水平 FOV、1–2MP），不依赖高精地图。提供 ONNX Runtime 推理，CPU/GPU/ROS 2 三条构建路线，附 Apache 2.0 许可与 AI 模型权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合端到端 AI 架构：三个开源模型 AutoSpeed/AutoSteer/AutoDrive
- 单目前视摄像头即可运行，无高精地图依赖
- CPU/GPU/ROS 2 三条构建路线，含预构建 DEB 包与 Docker 容器
- Apache 2.0 许可并开放 AI 模型权重

## 适用场景

- 为量产乘用车集成入门级 L2 驾驶辅助功能
- 在测试数据视频上做开环场景验证与可视化
- 面向客车、卡车的运输物流场景适配

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L51: We utilize a **Hybrid End-to-End AI Architecture** as the core of Vision Pilot in which data is processed in parall
> L56: 1. AutoSpeed - Closest in-path object detection
> L29: We offer the complete codebase as free and fully open-source, including AI model weights to help democratize access

## 星数曲线

```mermaid
xychart-beta
    title "autowarefoundation/vision_pilot 星数(近 15 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 927 --> 947
    line [928, 929, 931, 932, 934, 936, 937, 938, 939, 941, 942, 944, 945, 946, 946]
```

2026-11-23 928 → 2026-12-22 946（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5fc1e6e2d687` · [字段定义](../../DATASET.md)*
