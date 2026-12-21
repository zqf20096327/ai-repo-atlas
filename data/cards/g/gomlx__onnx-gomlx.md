# gomlx/onnx-gomlx

⭐ 76 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/gomlx/onnx-gomlx) · 个人维护

**Go 开发者的 ONNX 模型转换与推理库**

将 ONNX 格式模型转换为 GoMLX（Go 语言的加速机器学习框架），支持在不引入 ONNX Runtime 或 Python 的前提下用 Go 执行推理，并可利用 GoMLX 的自动微分与训练循环对导入的模型做微调，再将权重导出回 ONNX 模型。支持动态 shape 后端（go、onnx:cpu）与静态 shape 后端（XLA PJRT），README 说明尚未覆盖全部 ONNX 算子，遇到未转换的算子需提交 issue。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ONNX 模型导入 GoMLX 进行推理与微调，微调权重可导回 ONNX
- 推理无需包含 ONNX Runtime 或 Python，后端为 XLA/PJRT 或 Go portable
- 支持动态 shape 后端的可变 batch 与序列长度执行
- 可在模型前后用 GoMLX 扩展图像变换、归一化、模型组合等 ML 处理

## 适用场景

- 在 Go 服务中直接运行 ONNX 模型做推理
- 用 GoMLX 训练循环微调 inference-only 的 ONNX 模型
- 为模型添加前后处理并组合成 ensemble

## 场景标签

`微调` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: ONNX-GoMLX converts ONNX models (`.onnx` suffix) to
> L25: 2. **Inference**: use an ONNX file using Go and not having to include ONNX Runtime (or Python)
> L44: But **not all operations ("ops") are converted yet**.

## 星数曲线

```mermaid
xychart-beta
    title "gomlx/onnx-gomlx 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-04", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 70 --> 77
    line [71, 72, 73, 74, 75, 76, 76]
```

2026-11-22 71 → 2026-12-21 76（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `58f1803adfe0` · [字段定义](../../DATASET.md)*
