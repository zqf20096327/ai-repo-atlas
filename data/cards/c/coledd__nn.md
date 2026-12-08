# coledd/nn

⭐ 38 · C · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/coledd/nn) · 组织维护

**面向单片机与嵌入式系统的轻量神经网络 C 库**

一个可直接拖入嵌入式工程的纯 C 神经网络库（nn.[ch]，仅依赖 <math.h>），附带一组模型工具：剪枝、8-bit 量化/反量化、模型格式导入导出与摘要。仓库含 8 个自包含示例（MNIST 手写识别、手势/跌倒检测的 RNN/GRU/LSTM、唤醒词、图像分类、血细胞检测、电机预测性维护），每个示例带独立 Makefile，覆盖构造、训练、评估与在目标上推理的完整流程；音频/振动特征提取（FFT、log-mel）代码可随固件部署。桌面侧训练，支持 make stm32 交叉编译到 Cortex-M33。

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

- 纯 C 实现的神经网络库，可直接并入嵌入式工程，无额外依赖
- 提供模型剪枝、8-bit 量化/反量化与三种模型文件格式互转工具
- 8 个示例覆盖图像、音频、加速度计与振动信号等输入形态
- 支持在 Cortex-M 上用 CMSIS-DSP 替换 FFT 以加速特征提取

## 适用场景

- 在单片机上运行手写数字或图像分类推理
- 给可穿戴设备的加速度计流做手势或跌倒检测
- 工业电机振动的故障模式识别与健康监测
- 基于麦克风 buffer 的唤醒词检测固件开发

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: This is a lightweight neural network library for use in microcontrollers and embedded systems.
> L15: 1. `nn.[ch]` - The neural net library, which can be pulled directly into your embedded project. Nothing else in thi

## 星数曲线

```mermaid
xychart-beta
    title "coledd/nn 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-11-08 38 → 2026-12-08 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `43bf6a33b954` · [字段定义](../../DATASET.md)*
