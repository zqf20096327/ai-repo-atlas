# Positronic-Robotics/positronic

⭐ 95 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Positronic-Robotics/positronic) · [官网](https://positronic.ro/) · 组织维护

**机器人 ML 全生命周期 Python 工具栈：采集数据、训练评估、部署推理**

面向操作机器人团队的端到端工具栈，覆盖硬件接入、数据采集与整理、策略训练与评估、推理部署到行为监控的完整周期。核心机制包括：不可变原始数据存储加 codec 惰性转换，使同一数据集可转为 LeRobot/GR00T/OpenPI 格式而无需重录；统一会话协议（WebSocket/gRPC）跨模型厂商接入推理服务；pimm 运行时以纯 Python 连接传感器、控制器与推理，无需 ROS。训练与推理服务器通过 Docker 服务运行。项目处于 alpha 阶段，API 可能大幅变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 数据集存储一次，通过 codec 惰性转换适配 LeRobot/GR00T/OpenPI 格式
- 统一推理会话协议 v1（WebSocket/gRPC），RemotePolicy 客户端跨厂商互换
- 手机（iPhone/Android）或 VR 头显 6-DOF 遥操作采集演示数据
- 纯 Python 实现，无需 ROS，提供数据集浏览器等 CLI 工具

## 适用场景

- 采集并整理机器人操作任务的演示数据集
- 在仿真与真实硬件上评估 VLA 策略模型
- 在 Franka/YAM 机械臂上部署推理并监控性能
- 同一数据集尝试不同 state/action 表示做训练实验

## 场景标签

`模型训练` `推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: Positronic is the open stack behind **PhAIL** — independent evaluation of VLA models on real robots and in simulati
> L33: Positronic is an end-to-end toolkit for building ML-driven robotics systems.
> L35: It covers the full lifecycle: bring new hardware online, capture and curate datasets, train and evaluate policies, 

## 星数曲线

```mermaid
xychart-beta
    title "Positronic-Robotics/positronic 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 86 --> 96
    line [87, 90, 91, 92, 93, 94, 95, 95]
```

2026-11-07 87 → 2026-12-07 95（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `49fe05c0b034` · [字段定义](../../DATASET.md)*
