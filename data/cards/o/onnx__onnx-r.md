# onnx/onnx-r

⭐ 50 · R · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/onnx/onnx-r) · [官网](https://onnx.ai/onnx-r/) · 个人维护

**在 R 语言中运行 ONNX 模型推理的接口包**

ONNX 的 R 语言接口，提供对 ONNX 开放模型格式（深度学习与传统 ML）的读写与推理能力。ONNX 定义可扩展计算图、内置算子与标准数据类型，本包当前聚焦推理（scoring）所需能力，实现不同框架间模型的互操作。注意：该包目前已停止维护，且与当前版本的 onnx Python 包不兼容，ONNX 项目计划于 2027 年 1 月 31 日后若无新维护者则弃用并归档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 ONNX 开放模型格式的 R 语言接口
- 支持深度学习与传统 ML 模型的计算图表示
- 当前聚焦推理（scoring）能力

## 适用场景

- 在 R 环境中加载并运行 ONNX 格式模型进行推理
- 在不同深度学习框架间交换模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: This is the R Interface to Open Neural Network Exchange (ONNX). ONNX is an open ecosystem that empowers AI developer
> L8: data types. Currently we focus on the capabilities needed for inferencing (scoring).

## 星数曲线

```mermaid
xychart-beta
    title "onnx/onnx-r 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-31", "2027-01-01"]
    y-axis "stars" 48 --> 51
    line [49, 50, 50]
```

2026-12-19 49 → 2027-01-01 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `68fbc09c911e` · [字段定义](../../DATASET.md)*
