# visionpilot-project/VisionPilot

⭐ 45 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/visionpilot-project/VisionPilot) · [官网](https://visionpilot-project.github.io/visionpilot-page/) · 组织维护

**自动驾驶仿真感知平台：车道/目标检测与控制**

基于 Python 的模块化自动驾驶研究与原型系统，完整集成 BeamNG.tech 仿真器与 Foxglove 可视化。感知管线融合传统 CV 与深度学习（YOLOv11、CNN、UFLD），支持多车道检测、交通标志与信号灯识别、多类别目标检测及相机/LiDAR/雷达传感器融合；控制侧提供 MPC 转向、巡航控制与 AEB。运行需安装 BeamNG.tech、pip 依赖及从 Release 下载预训练模型包；微服务容器化架构为规划中设计，当前各模型在本地进程内运行，CARLA 集成处于路线图阶段。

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

- YOLOv11/CNN/UFLD 与传统 CV 融合的车道、标志、信号灯、目标检测
- 相机、LiDAR、雷达多传感器融合与 Foxglove 实时可视化
- MPC 转向、巡航控制（CC）与自动紧急制动（AEB）
- YAML 模块化配置系统

## 适用场景

- 在 BeamNG.tech 仿真环境中做车道保持与感知算法实验
- 测试 AEB、巡航控制等安全功能场景
- 演示多传感器融合与实时点云可视化

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L9: A modular Python project for autonomous driving research and prototyping, fully integrated with the BeamNG.tech simu
> L11: - **Multi-Lane Detection**: UFLD, Traditional CV
> L113: The simulation will initialize BeamNG.tech, load the perception models, and begin streaming sensor data and AI pre

## 星数曲线

```mermaid
xychart-beta
    title "visionpilot-project/VisionPilot 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 40 --> 46
    line [41, 42, 43, 44, 45, 45]
```

2026-11-02 41 → 2026-12-05 45（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `6a840b2ecaf7` · [字段定义](../../DATASET.md)*
