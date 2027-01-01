# PteroLabsAI/PteroSim-UAV-Simulator

⭐ 168 · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/PteroLabsAI/PteroSim-UAV-Simulator) · [官网](https://pterolabs.ai/) · 组织维护

**面向无人机开发测试研究的仿真平台，支持 PX4/ArduPilot SITL**

PteroSim 是一个 UAV 仿真平台，供无人机开发、测试与研究使用。提供 6-DOF 飞行动力学（基于 JSBSim）、PX4/ArduPilot/Betaflight SITL 支持、手柄/键盘手动飞行，传感器仿真覆盖 IMU、GPS、气压计、相机、深度相机等，并支持绳索、绞盘、抓手、网枪、降落伞等载荷。通过 gRPC API 和 Python SDK 可编程控制多机。机型以 JSBSim XML + glTF 文件夹形式发布，可自由复制修改。以安装包形式发布，专有软件，功能按 Free/Edu/Pro 许可分级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 PX4、ArduPilot、Betaflight 三种 SITL 仿真
- gRPC API 与 Python SDK 可编程控制，支持多机（Edu/Pro）
- 机型为松散发布的 JSBSim XML + glTF 文件夹，任意许可层可复制修改
- 传感器仿真含 IMU/GPS/气压计/空速/相机/深度相机

## 适用场景

- 在仿真环境中开发调试 PX4/ArduPilot 固件
- 用 Python SDK 编写脚本控制仿真中的多架无人机
- 修改自带机型 XML 定义自己的飞行器
- 进行风与湍流条件下的飞行研究（Edu/Pro）

## 场景标签

 · 领域:机器人/无人机仿真

## 证据(README 行号)

> L32: PteroSim is a UAV simulation platform for drone development, testing, and research.
> L102: PteroSim is proprietary software by PteroLabs AI.

## 星数曲线

```mermaid
xychart-beta
    title "PteroLabsAI/PteroSim-UAV-Simulator 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2027-01-01"]
    y-axis "stars" 152 --> 169
    line [153, 154, 156, 157, 159, 162, 163, 164, 165, 166, 167, 168, 168]
```

2026-12-03 153 → 2027-01-01 168（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2245cac041a8` · [字段定义](../../DATASET.md)*
