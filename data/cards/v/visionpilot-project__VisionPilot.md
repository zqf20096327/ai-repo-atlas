# visionpilot-project/VisionPilot

⭐ 48 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/visionpilot-project/VisionPilot) · [官网](https://visionpilot-project.github.io/visionpilot-page/) · 个人维护

**面向自动驾驶研究者的 BeamNG 仿真感知与控制平台**

基于 BeamNG.tech 模拟器的模块化 Python 项目，用于自动驾驶研究与原型验证。感知侧使用 UFLDv2 车道检测、YOLO 目标/交通灯/标志检测与 CNN 标志分类，控制侧采用 MPC 并以 PID 为基线，配备相机/LiDAR/毫米波雷达多传感器套件，经 Foxglove 实时可视化。运行需先安装 BeamNG.tech，并从 release 下载预训练模型权重。当前架构重构中：传统 CV 车道管线已移除，车辆暂不能自主转向；容器化微服务架构为设计文档，现阶段模型在进程内运行。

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

- UFLDv2 车道点投影至地面并拟合 MPC 跟随的车道中心多项式
- YOLO 多类目标检测（车辆/行人/骑行者）与标志、信号灯检测分类
- 前向雷达用于紧急制动与巡航控制，LiDAR 用于障碍检测
- YAML 模块化配置；规划的容器化微服务架构（每感知任务一个 Flask 服务）

## 适用场景

- 在 BeamNG.tech 仿真中测试车道保持与感知管线
- 搭建 AEB、ACC 等驾驶辅助功能原型
- 通过 Foxglove 查看 LiDAR 点云与车辆遥测

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L9: A modular Python project for autonomous driving research and prototyping, built on the BeamNG.tech simulator. Vision
> L11: - **Lane Detection**: UFLDv2 lane points projected to the ground plane and fitted in metric vehicle coordinates
> L16: - **Control**: MPC for steering and speed, with a PID controller as a baseline

## 星数曲线

```mermaid
xychart-beta
    title "visionpilot-project/VisionPilot 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-29", "2026-12-03", "2026-12-12", "2026-12-17", "2026-12-19"]
    y-axis "stars" 42 --> 49
    line [43, 44, 45, 46, 48, 48]
```

2026-11-20 43 → 2026-12-19 48（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `fef53f5344c1` · [字段定义](../../DATASET.md)*
