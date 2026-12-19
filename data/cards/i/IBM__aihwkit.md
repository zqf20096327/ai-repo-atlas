# IBM/aihwkit

⭐ 540 · Jupyter Notebook · MIT · 推送 2026-12-15 · [GitHub](https://github.com/IBM/aihwkit) · [官网](https://aihwkit.readthedocs.io) · 组织维护

**面向 AI 研究者的模拟存内计算器件模拟与训练工具包**

IBM 开源的 Python 工具包，用于在 AI 场景下探索和使用存内计算（in-memory computing）器件。包含两部分：PyTorch 集成（模拟全连接/卷积/LSTM 层、SGD 优化器、Tiki-Taka 原位训练、基于百万级 PCM 芯片实测校准的统计推理模型、硬件感知训练）与 C++/CUDA 模拟器（噪声、ADC/DAC 离散化、器件差异等非理想性建模）。另有器件预设库、实验模块、预训练模型自动转换为模拟层，并接入 AIHW Composer 云端平台。当前为 beta 阶段，需 Python 3.12-3.14。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- PyTorch 集成：模拟层模块、SGD 优化器与 Tiki-Taka 原位训练
- C++/CUDA 模拟器支持 ADC/DAC 离散化、器件差异与噪声建模
- 基于 100 万 PCM 器件芯片实测校准的推理统计模型
- 预训练模型自动替换 linear/conv 层为模拟层

## 适用场景

- 在真实硬件前模拟模拟存内计算器件上的神经网络训练与推理
- 对预训练模型做硬件感知训练以提升在模拟硬件上的鲁棒性
- 按可调参数探索不同存储器件材料的训练/推理行为

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: _IBM Analog Hardware Acceleration Kit_ is an open source Python toolkit for
> L30: A series of primitives and features that allow using the toolkit within
> L48: A high-performant (CUDA-capable) C++ simulator that allows for

## 星数曲线

```mermaid
xychart-beta
    title "IBM/aihwkit 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-28", "2026-12-03", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 529 --> 540
    line [530, 531, 533, 534, 535, 534, 536, 537, 538, 539, 539]
```

2026-11-20 530 → 2026-12-19 539（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `65bd6e5adb7d` · [字段定义](../../DATASET.md)*
