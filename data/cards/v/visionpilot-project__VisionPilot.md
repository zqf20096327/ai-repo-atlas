# visionpilot-project/VisionPilot

⭐ 48 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/visionpilot-project/VisionPilot) · [官网](https://visionpilot-project.github.io/visionpilot-page/) · 组织维护

**自动驾驶研究者的模块化仿真感知平台：车道检测+MPC 控制**

基于 BeamNG.tech 仿真器的模块化 Python 项目，面向自动驾驶研究与原型验证。感知端使用深度学习模型：UFLDv2 车道检测（在 BeamNG 画面上微调，夜间与隧道场景实测误差从 37.4px 降至 14.4px）、YOLO 多类目标/交通标志/红绿灯检测、前向雷达 AEB；控制端用 MPC 做转向与速度控制，PID 作为基线。YAML 配置体系，Foxglove 实时可视化遥测。需自备 BeamNG.tech 研究版许可与 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- UFLDv2 车道模型基于 BeamNG 自动生成标签微调，覆盖夜间/隧道场景
- MPC 转向与速度控制，PID 作为基线对比
- YOLO 目标/交通标志/红绿灯检测 + 前向雷达 AEB
- Foxglove Studio 实时 LiDAR 点云与遥测可视化

## 适用场景

- 在 BeamNG.tech 中搭建自动驾驶感知与控制原型
- 测试车道保持模型在夜间、隧道等光照条件下的表现
- 学术研究中对比微调前后车道检测模型的误差指标
- 通过 Foxglove 查看仿真中的传感器数据流

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L13: A modular Python project for autonomous driving research and prototyping, built on the BeamNG.tech simulator. Visio
> L15: - **Lane Detection**: UFLDv2 fine-tuned on BeamNG footage (about 2-3x lower lane error than the stock weights, see 
> L37: - **NVIDIA GPU with CUDA**: the lane model does not run without it. Tested on an RTX 3070

## 星数曲线

```mermaid
xychart-beta
    title "visionpilot-project/VisionPilot 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2026-12-17", "2027-01-01"]
    y-axis "stars" 43 --> 49
    line [44, 45, 46, 48, 48]
```

2026-12-02 44 → 2027-01-01 48（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5441ff4cd928` · [字段定义](../../DATASET.md)*
