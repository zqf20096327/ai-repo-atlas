# onnx/tensorflow-onnx

⭐ 2,564 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/onnx/tensorflow-onnx) · 组织维护

**把 TensorFlow/Keras/tfjs/tflite 模型转换为 ONNX 格式的工具**

tf2onnx 通过命令行或 Python API 将 TensorFlow 2.x、Keras、TensorFlow.js（实验性）与 tflite 模型转换为 ONNX 格式。转换过程包含 protobuf 格式转换、类型映射、子图重写与 NHWC→NCHW 转置插入等步骤；支持 --opset 指定目标 opset（默认 15）、checkpoint/graphdef 格式输入、自定义 op 映射，并提供 saved_model/checkpoint/tflite/tfjs 等转换入口。可通过 pypi 安装或源码构建。tensorflow.js 支持为实验性，并非所有模型都能正确转换。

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

- 命令行与 Python API 两种转换方式（tf2onnx.convert 与 python -m tf2onnx.convert）
- 支持 saved_model、checkpoint、graphdef、tflite、tfjs 输入格式
- 支持指定 ONNX opset（默认 opset-15），并提供自定义 op 映射接口
- 提供 run_pretrained_models.py 校验转换后模型在 ONNX 后端的输出与性能

## 适用场景

- 把已有的 TensorFlow/Keras 模型导出为 ONNX 以便在其他运行时使用
- 将移动端 tflite 模型转回 ONNX 格式
- 通过 run_pretrained_models.py 对比 TensorFlow 与 ONNX Runtime 的推理结果与时延

## 场景标签

 · 领域:深度学习/模型转换工具

## 证据(README 行号)

> L1: # tf2onnx - Convert TensorFlow, Keras, Tensorflow.js and Tflite models to ONNX.
> L5: tf2onnx converts TensorFlow (tf-2.x), keras, tensorflow.js and tflite models to ONNX via command
> L66: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "onnx/tensorflow-onnx 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-15", "2026-12-27"]
    y-axis "stars" 2560 --> 2566
    line [2562, 2561, 2562, 2563, 2564, 2565, 2564, 2564]
```

2026-11-28 2,562 → 2026-12-27 2,564（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `248bff896e8f` · [字段定义](../../DATASET.md)*
