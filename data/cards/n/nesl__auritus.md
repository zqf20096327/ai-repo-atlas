# nesl/auritus

⭐ 24 · C++ · BSD-3-Clause · 推送 2026-12-14 · [GitHub](https://github.com/nesl/auritus) · 组织维护

**面向研究者的耳戴式设备运动模型训练与优化工具包**

UCLA 发布的开源优化工具包，用于耳戴式设备（earables）人体运动模型与滤波器的训练开发。包含四个模块：数据采集、数据标注、滤波器开发部署、模型开发部署，附 243 万惯性采样、45 名志愿者、34 种头部姿态与 9 种活动的开源数据集。通过硬件在环（HIL）优化器与 TinyML 接口生成轻量实时模型，用于活动检测与头部姿态跟踪；提供摔倒检测、双耳音频渲染、AR 交互三个示例应用。依赖 MATLAB R2021b 与 TensorFlow 2.5.0，需 macOS 计算机与 Ubuntu GPU 工作站。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 包含 2.43 百万惯性采样的开源数据集（34 种头部姿态、9 种活动、45 名志愿者）
- 硬件在环（HIL）优化器与 TinyML 接口训练轻量实时模型（6-13 kB 活动检测模型、20 kB 头部姿态滤波器）
- 四个模块覆盖数据采集、标注、滤波与模型开发部署全流程
- 提供摔倒检测、双耳音频渲染、AR 交互三个示例应用

## 适用场景

- 用自己的 eSense 耳戴设备采集并标注自定义运动数据集
- 训练可在耳戴设备上实时运行的小型活动检测模型
- 开发基于惯性数据的头部姿态跟踪滤波器
- 复现论文中的摔倒检测或 AR 交互原型应用

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L11: Smart ear-worn devices (called earables) are being equipped with various onboard sensors and algorithms, transformi
> L15: There are four modules in Auritus. We provide the necessary code and guide to work with each module in four models,
> L30: - A GPU Workstation running Ubuntu 20.04 (to train TinyML models and perform NAS).

## 星数曲线

```mermaid
xychart-beta
    title "nesl/auritus 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-18"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-14 24 → 2026-12-18 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `8928badb2dc7` · [字段定义](../../DATASET.md)*
