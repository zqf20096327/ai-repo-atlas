# coledd/nn

⭐ 38 · C · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/coledd/nn) · 组织维护

**面向微控制器与嵌入式系统的轻量级 C 神经网络库**

用 C 编写的轻量神经网络库，核心 nn.[ch] 可直接嵌入固件，无需其他文件。仓库附带模型工具链：剪枝、8-bit 量化/反量化、格式转换与模型摘要；桌面侧提供 CSV 数据准备、WAV 解码、音频特征与 FFT 提取工具。包含 9 个自包含示例（字符识别、手势/跌倒检测、唤醒词、图像分类、目标检测、预测性维护），各带 Makefile、训练/评估程序与架构说明；部分示例含 STM32 STWIN.box 固件，make stm32 交叉编译至 Cortex-M。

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

- 核心库单文件对（nn.[ch]）可直接拉入嵌入式项目
- 模型工具链：剪枝、8-bit 量化/反量化、三种模型格式转换
- 9 个示例覆盖 MNIST、手势、跌倒检测、唤醒词、图像分类、血细胞检测、工业故障预测
- 提供 STM32 STWIN.box 固件与 make stm32 交叉编译路径

## 适用场景

- 在微控制器上运行训练好的神经网络做推理
- 对嵌入模型做剪枝与 8-bit 量化以缩小体积
- 按示例流程在桌面训练并部署到嵌入式目标

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: This is a lightweight neural network library for use in microcontrollers and embedded systems.
> L15: 1. `nn.[ch]` - The neural net library, which can be pulled directly into your embedded project. Nothing else in thi

## 星数曲线

```mermaid
xychart-beta
    title "coledd/nn 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-11-29 38 → 2026-12-28 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `cee3f2e716b7` · [字段定义](../../DATASET.md)*
