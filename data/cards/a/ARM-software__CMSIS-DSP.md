# ARM-software/CMSIS-DSP

⭐ 1,149 · C · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/ARM-software/CMSIS-DSP) · [官网](https://arm-software.github.io/CMSIS-DSP) · 组织维护

**给嵌入式开发者的 Cortex-M/A 优化计算内核库**

面向 Cortex-M 与 Cortex-A 的优化计算内核库，提供基础数学、滤波、FFT/MFCC/DCT 变换、统计与经典 ML（SVM、聚类距离）等内核，支持 f64 至 q7 多种定点/浮点数据类型，并在 Helium/Neon 扩展可用时使用向量化实现。附带 C++ 头文件 API（DSP++）、实验性 autodiff 扩展和兼容 NumPy 的 Python 包装器（pip 安装），支持 CMSIS-Pack、cmake、Makefile、Zephyr 等多种构建方式。库内核不自行检查使用条件，需上层算法保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供滤波、FFT/MFCC/DCT、统计与经典 ML 内核，支持 f64/f32/f16/q31/q15/q7 数据类型
- Helium/Neon 扩展可用时自动/配置启用向量化实现
- DSP++ C++ API 支持循环融合，header-only 可选
- Python 包装器兼容 NumPy、支持定点运算，可在 Google Colab 运行

## 适用场景

- 在 Cortex-M/A 嵌入式设备上实现滤波与频谱分析算法
- 为嵌入式端经典 ML 推理（SVM、聚类）调用优化内核
- 在 Python/Colab 中设计定点算法后迁移到 C 实现
- 通过 Zephyr/Keil/CMake 集成到嵌入式工程构建

## 场景标签

 · 领域:嵌入式系统/信号处理计算库

## 证据(README 行号)

> L7: CMSIS-DSP is an optimized compute library for embedded systems (DSP is in the name for legacy reasons).
> L45: * Classical ML (Support Vector Machine, Distance functions for clustering ...)
> L69: With this wrapper you can design your algorithm in Python using an API as close as possible to the C API. The wrapp

## 星数曲线

```mermaid
xychart-beta
    title "ARM-software/CMSIS-DSP 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1143 --> 1151
    line [1144, 1145, 1146, 1150, 1149, 1147, 1145, 1146, 1147, 1148, 1149, 1148, 1149, 1149]
```

2026-12-03 1,144 → 2027-01-01 1,149（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `13db46992310` · [字段定义](../../DATASET.md)*
