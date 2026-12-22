# Positronic-Robotics/positronic

⭐ 95 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Positronic-Robotics/positronic) · [官网](https://positronic.ro/) · 组织维护

**机器人 ML 开发全流程工具链：数据采集、训练与推理评估**

端到端 Python 工具链，覆盖机器人 ML 生命周期：接入硬件、通过手机/VR 遥操作采集演示数据、用 codec 将同一份原始数据转换为 LeRobot/GR00T/OpenPI 格式、经统一推理 API（WebSocket/gRPC）在仿真与真机上评估策略。不依赖 ROS，包含数据集查看器与 pimm 运行时。当前为 alpha 阶段，API 可能大幅变更；硬件驱动 extras 仅支持 Linux，训练需使用各模型的 Docker 服务。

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

- 数据集库支持一次存储、多种状态/动作表示转换，无需重录
- 统一会话协议的离板推理 API，可互换对接 LeRobot/GR00T/OpenPI 服务器
- pimm 运行时以纯 Python 连接传感器、控制器与推理，无 ROS 启动文件
- 支持手机（iPhone/Android）与 VR 头显 6-DOF 遥操作采集数据

## 适用场景

- 为操作任务快速搭建遥操作数据采集流程
- 同一份演示数据尝试不同模型训练并比较
- 在仿真与真实硬件上以统一 API 评估 VLA 策略

## 场景标签

`模型训练` `MLOps` · 领域:训练与推理

## 证据(README 行号)

> L13: Positronic is the open stack behind **PhAIL** — independent evaluation of VLA models on real robots and in simulati
> L34: Positronic is an end-to-end toolkit for building ML-driven robotics systems.
> L67: ### Connect ANY Hardware to ANY Model: Unified Inference API

## 星数曲线

```mermaid
xychart-beta
    title "Positronic-Robotics/positronic 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-22"]
    y-axis "stars" 89 --> 96
    line [90, 91, 92, 93, 94, 95, 95]
```

2026-11-23 90 → 2026-12-22 95（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `f1d5671a1160` · [字段定义](../../DATASET.md)*
