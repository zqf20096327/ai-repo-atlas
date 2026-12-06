# gomlx/onnx-gomlx

⭐ 73 · Go · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/gomlx/onnx-gomlx) · 组织维护

**将 ONNX 模型转换为 GoMLX 的库，支持 Go 推理与微调**

ONNX-GoMLX 将 .onnx 模型转换为 GoMLX（Go 的加速机器学习框架），主要用途有两类：一是将仅推理的 ONNX 模型导入 GoMLX，利用其自动微分与训练循环做微调，并可导出回 ONNX 格式；二是在 Go 中直接运行 ONNX 文件而无需引入 ONNX Runtime 或 Python。支持通过 GoMLX 扩展模型的前后处理（图像变换、归一化、模型组合、集成等）。README 说明并非所有 ONNX 算子都已转换，遇到缺失算子需提 issue；未来计划包括为 GoMLX 创建 ONNX 后端。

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

- ONNX 模型与 GoMLX 双向转换：导入推理、微调后可导回 ONNX
- Go 推理无需 ONNX Runtime 或 Python（后端为 XLA/PJRT）
- 支持动态形状执行（exec.WithDynamicAxes），后端如 GOMLX_BACKEND=go / onnx:cpu
- 提供示例模型 all-MiniLM-L6-v2 与开发/演示 notebook

## 适用场景

- 在 Go 服务中直接加载并运行 ONNX 模型推理
- 用 GoMLX 的自动微分对 ONNX 模型做微调
- 组合或扩展已有 ONNX 模型并加入自定义前后处理

## 场景标签

`微调` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: ONNX-GoMLX converts ONNX models (`.onnx` suffix) to
> L21: 1. **Fine-tuning**: import an inference-only ONNX model to GoMLX and use its auto-differentiation and training loop
> L24: 2. **Inference**: use an ONNX file using Go and not having to include ONNX Runtime (or Python)

## 星数曲线

```mermaid
xychart-beta
    title "gomlx/onnx-gomlx 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-20", "2026-11-25", "2026-12-04", "2026-12-06"]
    y-axis "stars" 69 --> 74
    line [70, 71, 72, 73, 73]
```

2026-11-06 70 → 2026-12-06 73（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2d49868cb78c` · [字段定义](../../DATASET.md)*
