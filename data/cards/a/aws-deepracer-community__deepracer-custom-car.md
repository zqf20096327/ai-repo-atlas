# aws-deepracer-community/deepracer-custom-car

⭐ 17 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/aws-deepracer-community/deepracer-custom-car)

**为 DeepRacer 与树莓派自制车提供升级版 ROS2 软件栈**

为 AWS DeepRacer 车与基于树莓派 4/5 的自制兼容车提供定制软件栈：包含编译安装脚本、WLToys A979+树莓派的车体搭建图纸与说明、USB 刷机工具。核心机制包括压缩图像传输的感知管线、OpenVINO/TFLite 推理引擎可选、差速驱动替代舵机、ROS Bag 日志记录推理结果与车辆健康指标。默认使用 apt/deb 预编译包，车端无需编译；APT 签名密钥过期需手动刷新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持原版 DeepRacer、树莓派 4/5 三种硬件形态
- 推理引擎可选 OpenVINO（CPU/GPU/NCS2）或 TensorFlow Lite
- 差速驱动（diffdrive）可从 Web 控制台切换替代舵机传动
- C++ 日志节点默认于 Jazzy，CPU 占用较 Python 版低约 80–90%

## 适用场景

- 为原版 DeepRacer 车刷入 Ubuntu 24.04 并安装社区软件栈
- 用树莓派与 WLToys A979 自制 DeepRacer 兼容车
- 录制 ROS Bag 分析推理延迟与车辆健康状态

## 场景标签

 · 领域:机器人/自动驾驶小车

## 证据(README 行号)

> L8:  - Build and install scripts for a custom ROS2 software stack for DeepRacer, supporting original DeepRacer, Raspberr
> L34: - Inference using OpenVINO with Intel GPU (original DeepRacer), OpenVINO with Myriad Neural Compute Stick (NCS), or

## 星数曲线

```mermaid
xychart-beta
    title "aws-deepracer-community/deepracer-custom-car 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-29 17 → 2026-12-28 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `51a93f857e9a` · [字段定义](../../DATASET.md)*
