# visionpilot-project/VisionPilot

⭐ 48 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/visionpilot-project/VisionPilot) · [官网](https://visionpilot-project.github.io/visionpilot-page/) · 组织维护

**面向自动驾驶研究的仿真感知平台：在 BeamNG 中运行**

基于 BeamNG.tech 仿真器的模块化 Python 项目，用于自动驾驶研究与原型验证。感知侧使用 UFLDv2 车道检测、YOLO 多类目标检测、CNN 交通标志分类，控制侧用 MPC（附 PID 基线），并集成前/后雷达实现紧急制动与巡航控制。通过 Foxglove Studio 实时可视化 LiDAR 点云与车辆遥测。需要先自行下载安装 BeamNG.tech 仿真器，预训练模型从 GitHub Release 下载；多摄像头尚未支持，交通灯/标志检测结果目前仅显示、未参与决策。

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

- UFLDv2 车道点投影到地面并拟合 MPC 跟随的车道中心多项式
- YOLOv11 + CNN 覆盖目标检测、交通灯与标志的分类检测
- 前视 LiDAR（80 线）+ 前/后雷达构成多传感器套件，支持 AEB 与自适应巡航
- 规划中的微服务架构：各感知任务为独立 Flask 服务并由 Aggregator 编排

## 适用场景

- 在 BeamNG 仿真环境里测试车道保持与横向控制算法
- 为 AEB/ACC 等驾驶辅助功能做雷达感知的仿真验证
- 通过 Foxglove 查看传感器数据流与感知输出做调试
- 研究低成本下不依赖真车的自动驾驶感知管线

## 场景标签

`目标检测` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: A modular Python project for autonomous driving research and prototyping, built on the BeamNG.tech simulator. Vision
> L11: - **Lane Detection**: UFLDv2 lane points projected to the ground plane and fitted in metric vehicle coordinates
> L16: - **Control**: MPC for steering and speed, with a PID controller as a baseline

## 星数曲线

```mermaid
xychart-beta
    title "visionpilot-project/VisionPilot 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-03", "2026-12-12", "2026-12-17", "2026-12-25"]
    y-axis "stars" 42 --> 49
    line [43, 44, 45, 46, 48, 48]
```

2026-11-26 43 → 2026-12-25 48（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `e92fa086f15f` · [字段定义](../../DATASET.md)*
