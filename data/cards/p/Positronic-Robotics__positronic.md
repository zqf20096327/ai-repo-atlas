# Positronic-Robotics/positronic

⭐ 95 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/Positronic-Robotics/positronic) · [官网](https://positronic.ro/) · 组织维护

**机器人 ML 开发全生命周期工具栈：采集数据、训练评估、部署推理**

面向操作臂（manipulation）团队的 Python 工具栈，覆盖从硬件接入、遥操作采集数据、数据集管理到训练评估与部署的完整流程。核心机制包括：原始数据一次性存储后通过 codec 延迟转换为 LeRobot/GR00T/OpenPI 格式、统一的 WebSocket/gRPC 推理会话协议以跨厂商切换模型、无 ROS 的 pimm 运行时连接传感器与控制器。训练与推理服务器经由 Docker 服务运行；物理硬件驱动仅限 Linux 且需按机械臂型号安装额外依赖。README 声明项目处于 alpha 阶段，API 可能大幅变动。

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

- 数据集一次存储，codec 惰性转换适配 LeRobot/GR00T/OpenPI 多种格式
- 统一推理会话协议（WebSocket/gRPC），跨模型厂商可替换
- 手机或 VR 头显（Meta Quest、PSVR2）6-DOF 遥操作采集演示数据
- 提供数据集查看器与仿真/实机评估命令行工具

## 适用场景

- 用手机遥操作机械臂采集操作演示数据集
- 在同一份原始数据上尝试不同 state/action 表示训练策略
- 在仿真与真实硬件上评估 VLA 基础模型
- 搭建机器学习驱动的机械臂抓取系统

## 场景标签

`MLOps` `模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: Positronic is the open stack behind **PhAIL** — independent evaluation of VLA models on real robots and in simulati
> L35: It covers the full lifecycle: bring new hardware online, capture and curate datasets, train and evaluate policies, 
> L66: ### Connect ANY Hardware to ANY Model: Unified Inference API

## 星数曲线

```mermaid
xychart-beta
    title "Positronic-Robotics/positronic 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 86 --> 96
    line [87, 90, 91, 92, 93, 94, 95]
```

2026-11-02 87 → 2026-12-05 95（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `708b57b8ad01` · [字段定义](../../DATASET.md)*
