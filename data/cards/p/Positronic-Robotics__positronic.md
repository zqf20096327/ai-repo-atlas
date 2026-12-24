# Positronic-Robotics/positronic

⭐ 95 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Positronic-Robotics/positronic) · [官网](https://positronic.ro/) · 组织维护

**机器人 ML 全生命周期工具栈：采集数据、训练评测 VLA 策略**

面向真实机器人 ML 开发的端到端 Python 工具栈，覆盖硬件接入、数据采集与整理、策略训练与评测、推理部署与监控。核心机制包括：不可变原始数据存储配合 codec 惰性变换，使同一数据集可转换为 LeRobot/GR00T/OpenPI 格式；统一会话协议（WebSocket/gRPC）跨厂商接入推理服务；pimm 运行时连接传感器、控制器与推理。无需 ROS。当前处于 alpha 阶段，API 可能大幅变动。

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

- 统一数据集库：一次录制，经 codec 转换为 LeRobot、GR00T、OpenPI 格式
- 统一推理 API：RemotePolicy 客户端可互换连接不同厂商模型服务器
- 支持手机/VR 头显 6-DOF 遥操作采集演示数据
- PhAIL 基准：对 VLA 模型在真实机器人与仿真中进行评测

## 适用场景

- 采集操作臂演示数据并转换为多个训练框架格式
- 在真实硬件与仿真中评测不同厂商的 VLA 策略
- 为操作机器人系统搭建数据与推理基础设施

## 场景标签

`模型评测` `MLOps` · 领域:评测与运维

## 证据(README 行号)

> L13: Positronic is the open stack behind **PhAIL** — independent evaluation of VLA models on real robots and in simulati
> L34: Positronic is an end-to-end toolkit for building ML-driven robotics systems.
> L36: It covers the full lifecycle: bring new hardware online, capture and curate datasets, train and evaluate policies, 

## 星数曲线

```mermaid
xychart-beta
    title "Positronic-Robotics/positronic 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-24"]
    y-axis "stars" 89 --> 96
    line [90, 91, 92, 93, 94, 95, 95]
```

2026-11-25 90 → 2026-12-24 95（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `00b69da89138` · [字段定义](../../DATASET.md)*
