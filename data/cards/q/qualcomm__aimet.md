# qualcomm/aimet

⭐ 2,770 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/qualcomm/aimet) · [官网](https://qualcomm.github.io/aimet-pages/releases/latest/index.html) · 组织维护

**为开发者提供训练后模型量化与压缩的工具库**

面向已训练神经网络的量化工具包，支持 ONNX 与 PyTorch 框架的模型。提供训练后量化（PTQ）与量化感知训练（QAT）两条路径，PTQ 覆盖 Calibration、AdaRound、SeqMSE、OmniQuant、SpinQuant 等技术表，并支持 RNN/LSTM/GRU 等循环模型的量化仿真。通过降低计算量与内存占用，便于模型部署到手机、笔记本等边缘设备。aimet-onnx 与 aimet-torch 发布于 PyPI，也可从源码构建；由 Qualcomm Innovation Center 维护，BSD 3-clause 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 ONNX 与 PyTorch 模型的后训练量化与量化感知训练
- PTQ 技术表覆盖 Calibration、AdaRound、SeqMSE、OmniQuant、SpinQuant 等 9 种技术
- 支持 RNN/LSTM/GRU 循环模型的量化仿真与 QAT
- 无需微调即可将 32-bit 浮点模型量化为 8-bit 定点模型

## 适用场景

- 把训练好的模型量化到 INT8 以便部署到手机等边缘设备
- 在 PyTorch 训练管线中直接调用量化 API 做 QAT
- 对难以量化的模型用 AdaRound 恢复量化后的精度

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: AIMET is a software toolkit for quantizing trained ML models.
> L11: AIMET supports models from the ONNX and PyTorch frameworks.
> L15: AIMET is designed to work with PyTorch and ONNX models.

## 星数曲线

```mermaid
xychart-beta
    title "qualcomm/aimet 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2748 --> 2772
    line [2750, 2751, 2752, 2753, 2754, 2755, 2754, 2755, 2758, 2760, 2761, 2763, 2765, 2766, 2767, 2768, 2769, 2770, 2770]
```

2026-11-27 2,750 → 2026-12-26 2,770（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `811be62486c0` · [字段定义](../../DATASET.md)*
