# KasperskyLab/knp

⭐ 60 · C++ · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/KasperskyLab/knp) · 组织维护

**给开发者在多种硬件上构建、训练和执行脉冲神经网络**

Kaspersky Neuromorphic Platform 是一个用于开发、训练和执行脉冲神经网络（SNN）的软件平台，提供 C++ 和 Python 两种使用方式，内置 CPU、GPU 后端及 Motiv-NT 开发的神经形态后端。支持创建和训练 SNN、将人工神经网络转换为脉冲网络、开发新的网络拓扑/突触可塑性模型/神经元模型，并面向机械臂、物联网、无人系统等应用场景。提供 deb 包、Python 开发包和源码构建三种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持创建并训练 SNN，输入数据类型覆盖遥测、事件、图像、3D、音频与触觉数据
- 支持将 ANN 转换为脉冲网络并训练
- 提供 CPU/GPU 后端与 Motiv-NT 神经形态后端，可在低功耗神经形态处理器上运行
- C++ 和 Python 双语言接口

## 适用场景

- 对遥测、图像、音频等输入数据做脉冲神经网络分类研究
- 将已有 ANN 转换为脉冲网络
- 在神经形态处理器/低功耗设备上部署基于 SNN 的应用方案
- 开发新的神经元模型与突触可塑性模型

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: The Kaspersky Neuromorphic Platform ("KNP" or "platform") is a software platform for developing, training and execut
> L11: - Create spiking neural networks (SNNs) and train these on various types of input data, such as telemetry, events, 
> L20: You can use the C++ and Python languages to accomplish these tasks. Along with CPU and GPU backends, the platform s

## 星数曲线

```mermaid
xychart-beta
    title "KasperskyLab/knp 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-26", "2026-11-29", "2026-12-06", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 53 --> 61
    line [55, 54, 56, 57, 58, 59, 60, 60]
```

2026-11-19 55 → 2026-12-18 60（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `6713626eac24` · [字段定义](../../DATASET.md)*
