# coledd/nn

⭐ 38 · C · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/coledd/nn) · 组织维护

**微控制器与嵌入式系统的轻量神经网络 C 库**

面向微控制器和嵌入式系统的轻量神经网络库：核心 nn.[ch] 可直接放入嵌入式工程，不依赖仓库其他部分。附带通用模型工具（剪枝、8 位量化/反量化、格式转换、模型摘要）和桌面端数据准备工具，以及 11 个自包含示例，覆盖手写数字识别、手势识别、跌倒检测、唤醒词检测、图像分类、血细胞检测、工业预测性维护等，每个示例含构建、训练、评估流程；部分示例提供 STM32 固件并可交叉编译。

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

- nn.[ch] 单独可嵌入固件，无额外依赖
- 模型剪枝与 8-bit 量化/反量化工具
- 音频特征提取（log-mel、FFT）可随固件部署，实时路径无动态分配
- 跌倒检测/预测性维护示例含 STM32U585 固件与 make stm32 交叉编译

## 适用场景

- 在微控制器上运行手势或跌倒检测
- 训练小型 CNN 做唤醒词检测并部署到固件
- 工业电机振动的故障模式识别
- 为嵌入式项目引入一个可裁剪的 C 神经网络库

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: This is a lightweight neural network library for use in microcontrollers and embedded systems.
> L13: The repository root holds the library itself and a set of general-purpose model tools (each works on a saved model 

## 星数曲线

```mermaid
xychart-beta
    title "coledd/nn 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-12-03 38 → 2027-01-02 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ea981e77d8f7` · [字段定义](../../DATASET.md)*
