# visionpilot-project/VisionPilot

⭐ 45 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/visionpilot-project/VisionPilot) · [官网](https://visionpilot-project.github.io/visionpilot-page/) · 个人维护

**面向自动驾驶研究的模块化仿真感知与控制平台**

基于 Python 的模块化自动驾驶研究与原型平台，集成 BeamNG.tech 仿真器与 Foxglove 实时可视化。感知管线结合传统 CV 与深度学习（YOLOv11、CNN、UFLD）实现车道线检测、交通标志/信号灯检测分类、多类目标检测；融合相机、LiDAR、雷达数据，支持 MPC 转向、ACC 与 AEB 控制。预训练模型需从 v0.1.0-alpha release 单独下载；当前感知模型以进程内方式运行，容器化微服务架构为设计文档状态；CARLA 集成尚在路线图中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- UFLD 与传统 CV 车道线检测融合，带多特征投票与光照条件检测
- YOLOv11 目标/交通灯/标志检测与 CNN 标志分类
- 相机+LiDAR+雷达多传感器融合与 MPC/ACC/AEB 控制
- YAML 模块化配置，Foxglove WebSocket 实时监控

## 适用场景

- 在 BeamNG.tech 中做自动驾驶感知算法的原型验证
- 测试车道检测在逆光、隧道、大雾等边缘场景的表现
- 研究多传感器融合与 MPC/ACC/AEB 控制策略

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L9: A modular Python project for autonomous driving research and prototyping, fully integrated with the BeamNG.tech simu
> L112: The simulation will initialize BeamNG.tech, load the perception models, and begin streaming sensor data and AI pre

## 星数曲线

```mermaid
xychart-beta
    title "visionpilot-project/VisionPilot 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-29", "2026-12-03", "2026-12-07"]
    y-axis "stars" 40 --> 46
    line [41, 42, 43, 44, 45, 45]
```

2026-11-07 41 → 2026-12-07 45（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `885b0cfb4c69` · [字段定义](../../DATASET.md)*
