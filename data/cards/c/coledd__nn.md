# coledd/nn

⭐ 38 · C · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/coledd/nn) · 组织维护

**给嵌入式/单片机开发者用的轻量 C 神经网络库**

面向微控制器与嵌入式系统的轻量级神经网络库，核心为可直接放入工程的 nn.[ch]，附模型工具（剪枝、量化/反量化、格式导入导出、summary）与 CSV/WAV/图像等数据处理工具。仓库含 8 个自包含示例（Makefile 各自独立），覆盖手写数字识别、手势/跌倒识别、唤醒词检测、图像分类、血细胞检测、电机故障预测，其中跌倒检测与预测性维护示例含可直接在 STM32 上运行的固件，量化后 8-bit 模型可部署。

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

- nn.[ch] 单库可直拉入嵌入式工程，无其他文件依赖
- 模型剪枝、8-bit 量化/反量化、多格式导入导出工具
- 8 个示例覆盖图像/音频/时序/检测等任务，各带 Makefile
- 跌倒检测与预测性维护示例提供 STWIN.box（STM32U585）固件，make stm32 交叉编译

## 适用场景

- 在微控制器上运行手写数字/手势/唤醒词等推理模型
- 对传感器时序数据做跌倒检测或设备故障预警
- 将浮点模型量化为 8-bit 以缩小体积部署到 MCU
- 以示例代码学习 CNN/RNN 在嵌入式端的构建与训练流程

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L11: This is a lightweight neural network library for use in microcontrollers and embedded systems.
> L15: 1. `nn.[ch]` - The neural net library, which can be pulled directly into your embedded project. Nothing else in thi

## 星数曲线

```mermaid
xychart-beta
    title "coledd/nn 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-11-24 38 → 2026-12-23 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c5a50dabd833` · [字段定义](../../DATASET.md)*
