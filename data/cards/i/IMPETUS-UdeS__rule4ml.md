# IMPETUS-UdeS/rule4ml

⭐ 21 · Python · GPL-3.0 · 推送 2026-11-19 · [GitHub](https://github.com/IMPETUS-UdeS/rule4ml) · 组织维护

**ML 模型在 FPGA 上的资源与延迟预综合估计工具**

rule4ml 提供 FPGA 上机器学习模型综合前的资源利用率（BRAM/DSP/FF/LUT）与推理延迟（时钟周期和间隔）估计，接受 Keras、QKeras、PyTorch、ONNX 输入，默认使用基于 wa-hls4ml 数据集训练的 Transformer 代理模型，另含预测器训练评估与数据集构建的 Jupyter 教程。适用于面向 FPGA 部署的模型开发者与研究者；限制包括仅支持特定层类型、四类板卡配置与特定 hls4ml/Vivado 版本，训练分布外的输入预测可能不准确。PyPI 发布，GPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预综合估计 BRAM/DSP/FF/LUT 与延迟（周期/间隔）
- 支持 Keras、QKeras、PyTorch、ONNX 模型输入
- 默认 Transformer 代理预测器，训练数据 wa-hls4ml 公开可获取
- 提供三个 Jupyter 教程笔记本（预测、训练、数据集构建）

## 适用场景

- 将 ML 模型部署到 FPGA 前估算资源占用
- 评估不同板卡与综合策略下的推理延迟
- 基于 wa-hls4ml 数据集训练自己的代理模型
- 构建合成的神经网络数据集

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L6: `rule4ml` is a tool designed for pre-synthesis estimation of FPGA resource utilization and inference latency for mac
> L470: The default predictors take Keras, QKeras, PyTorch or ONNX models and estimate FPGA resources (**BRAM**, **DSP**, 
> L478: If you use rule4ml in a publication, please cite:

## 星数曲线

```mermaid
xychart-beta
    title "IMPETUS-UdeS/rule4ml 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-24"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-25 20 → 2026-12-24 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bb10b145b882` · [字段定义](../../DATASET.md)*
