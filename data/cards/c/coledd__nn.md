# coledd/nn

⭐ 38 · C · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/coledd/nn) · 组织维护

**面向微控制器与嵌入式系统的轻量 C 语言神经网络库**

单个 nn.[ch] 文件即可直接嵌入固件的神经网络前向推理库，配套桌面端训练与模型工具：CSV 数据准备、音频 log-mel 特征提取、FFT、量化/反量化、剪枝、模型格式转换与摘要。仓库含 8 个自包含示例（MNIST 手写识别、手势/跌倒检测、唤醒词、图像分类、血细胞检测、电机故障预测），各自带 Makefile，可训练并评估网络，部分示例提供 STM32 固件与交叉编译路径。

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

- nn.[ch] 可单独拉入嵌入式项目，无需其他文件
- 量化为 8-bit 整数模型、神经元剪枝等模型缩减工具
- 音频特征链路（FFT/mel）分配无关、可跑在实时麦克风路径
- Cortex-M + CMSIS-DSP 下可用 arm_rfft_fast_f32 替换 FFT

## 适用场景

- 在微控制器上运行手写数字/手势/唤醒词识别
- 从加速度计振动数据预测电机七种故障模式
- 用 CNN 在嵌入式目标上分类图像或检测血细胞

## 场景标签

`模型量化` `推理引擎` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L11: This is a lightweight neural network library for use in microcontrollers and embedded systems.
> L15: 1. `nn.[ch]` - The neural net library, which can be pulled directly into your embedded project. Nothing else in thi

## 星数曲线

```mermaid
xychart-beta
    title "coledd/nn 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-11-26 38 → 2026-12-25 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3fd001f4c86c` · [字段定义](../../DATASET.md)*
