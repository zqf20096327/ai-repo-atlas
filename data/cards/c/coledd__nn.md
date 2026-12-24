# coledd/nn

⭐ 38 · C · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/coledd/nn) · 组织维护

**给嵌入式/单片机用的轻量神经网络 C 库**

用 C 编写的轻量神经网络库，可直接并入微控制器与嵌入式项目；仓库根目录另含通用模型工具（CSV 数据准备、音频特征提取、FFT、剪枝、8-bit 量化/反量化、模型格式转换与摘要），examples/ 下提供 8 个自包含示例（手写数字识别、手势识别、跌倒检测、唤醒词检测、图像分类、血细胞检测、预测性维护），每个示例带独立 Makefile 覆盖构建、训练与评估流程。库文件仅需 <math.h>，在 Cortex-M 上可用 CMSIS-DSP 替换 FFT 实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- nn.[ch] 单库可直接拉入嵌入式项目，无需其他文件
- 模型工具链：剪枝、8-bit 量化/反量化、三种模型格式转换
- 音频特征提取（log-mel、FFT）可随固件运行，初始化后无内存分配
- 示例覆盖 CNN/RNN/GRU/LSTM 及全卷积检测热图方案

## 适用场景

- 在微控制器固件里运行训练好的神经网络做推理
- 为传感器数据（加速度计、振动、音频）训练小型分类模型
- 把浮点模型量化为 8-bit 以缩小嵌入式模型体积

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L11: This is a lightweight neural network library for use in microcontrollers and embedded systems.
> L15: 1. `nn.[ch]` - The neural net library, which can be pulled directly into your embedded project. Nothing else in thi

## 星数曲线

```mermaid
xychart-beta
    title "coledd/nn 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-11-25 38 → 2026-12-24 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e4bcc7ec4a4c` · [字段定义](../../DATASET.md)*
