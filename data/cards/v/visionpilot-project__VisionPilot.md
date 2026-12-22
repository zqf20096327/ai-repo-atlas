# visionpilot-project/VisionPilot

⭐ 48 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/visionpilot-project/VisionPilot) · [官网](https://visionpilot-project.github.io/visionpilot-page/) · 个人维护

**基于 BeamNG.tech 的模块化自动驾驶仿真与感知研究平台**

面向自动驾驶研究与原型的模块化 Python 项目，构建于 BeamNG.tech 仿真器之上：使用 UFLDv2 做车道检测、YOLOv11 做多类目标/交通灯/标志检测、CNN 做标志分类，配 MCP 控制（PID 基线）实现转向与速度控制，通过 Foxglove 做实时可视化。使用前需自行下载安装 BeamNG.tech 与预训练模型包；README 声明架构重构进行中，传统 CV 车道管线已移除，重构落地前车辆不能自主转向。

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

- UFLDv2 车道点投影到地面并拟合为车辆坐标系下的车道多项式
- YOLOv11 多类目标检测与 CNN 标志分类，输出可由 Foxglove 实时查看
- MPC 转向与速度控制，PID 作为基线控制器
- 设计中的容器化微服务架构（Flask 感知服务 + Aggregator 编排）

## 适用场景

- 在 BeamNG.tech 仿真环境中做车道保持与感知算法原型
- 验证 AEB、自适应巡航等安全辅助功能的仿真表现
- 通过 Foxglove 查看 LiDAR 点云与车辆遥测数据

## 场景标签

`目标检测` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: A modular Python project for autonomous driving research and prototyping, built on the BeamNG.tech simulator. Vision
> L113: The simulation will initialize BeamNG.tech, load the perception models, and begin streaming sensor data and AI pre

## 星数曲线

```mermaid
xychart-beta
    title "visionpilot-project/VisionPilot 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-29", "2026-12-03", "2026-12-12", "2026-12-17", "2026-12-22"]
    y-axis "stars" 42 --> 49
    line [43, 44, 45, 46, 48, 48]
```

2026-11-23 43 → 2026-12-22 48（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `79d8c3fbd63c` · [字段定义](../../DATASET.md)*
