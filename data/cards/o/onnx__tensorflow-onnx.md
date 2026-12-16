# onnx/tensorflow-onnx

⭐ 2,564 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/onnx/tensorflow-onnx) · 组织维护

**将 TensorFlow/Keras/tfjs/tflite 模型转换为 ONNX 的工具**

tf2onnx 通过命令行或 Python API 将 TensorFlow 2.x、Keras、TensorFlow.js 与 tflite 模型转换为 ONNX 格式。支持 saved_model、checkpoint、graphdef 等输入格式，可指定目标 opset（默认 15）、转置 NCHW/NHWC、处理自定义算子域与大模型导出。通过 pypi、github 或源码安装；tensorflow.js 支持为实验性，且 TensorFlow 算子多于 ONNX，并非所有模型都能成功转换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 saved_model、checkpoint、graphdef、tfjs、tflite 五种输入格式转换
- 支持 --opset 指定目标 opset，默认 opset-15
- 支持 --inputs-as-nchw/--outputs-as-nchw 布局转置与自定义算子域标记
- 提供 --dequantize（tflite 量化模型转 float32，实验性）与 --large_model

## 适用场景

- 把 TensorFlow 训练的模型导出为 ONNX 供其他运行时使用
- 转换移动端 tflite 模型为 ONNX 格式
- 将 tfjs 浏览器模型迁移到 ONNX 生态（实验性）

## 场景标签

 · 领域:深度学习工具/模型互操作

## 证据(README 行号)

> L5: tf2onnx converts TensorFlow (tf-2.x), keras, tensorflow.js and tflite models to ONNX via command
> L6: line or python api.
> L66: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "onnx/tensorflow-onnx 星数(近 9 点)"
    x-axis ["2026-11-17", "2026-11-21", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2560 --> 2566
    line [2561, 2562, 2561, 2562, 2563, 2564, 2565, 2564, 2564]
```

2026-11-17 2,561 → 2026-12-16 2,564（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `13a6c727661e` · [字段定义](../../DATASET.md)*
