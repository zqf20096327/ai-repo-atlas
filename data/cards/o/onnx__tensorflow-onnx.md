# onnx/tensorflow-onnx

⭐ 2,564 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/onnx/tensorflow-onnx) · 组织维护

**开发者用的 TensorFlow 系模型转 ONNX 格式转换工具**

tf2onnx 将 TensorFlow 2.x、Keras、TensorFlow.js（实验性）与 TFLite 模型转换为 ONNX 格式，提供命令行与 Python API 两种方式。转换过程包括 protobuf 格式转换、类型映射、子图重写（如 transpose/lstm）、逐算子处理与图优化（去除冗余算子、融合算子等）。支持 saved model、checkpoint、graphdef 等输入格式，可用 --opset 指定 ONNX opset，支持 --large_model 大模型与自定义算子映射。tfjs 支持为实验性，非所有模型都能成功转换。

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

- 支持 saved model/checkpoint/graphdef/tflite/tfjs 多种输入格式
- 提供 CLI（tf2onnx 命令）与 Python API（from_keras/from_function/from_graph_def/from_tflite）
- 图优化步骤：移除冗余算子、消除 transpose、去重常量、算子融合
- 支持自定义算子映射与 --large_model 外部张量存储

## 适用场景

- 把 TensorFlow/Keras 训练好的模型转成 ONNX 供其他运行时推理
- 将移动端 TFLite 模型转回 ONNX 格式
- 验证转换后模型与原 TensorFlow 模型输出一致性（run_pretrained_models.py）

## 场景标签

 · 领域:深度学习/模型互操作工具

## 证据(README 行号)

> L1: # tf2onnx - Convert TensorFlow, Keras, Tensorflow.js and Tflite models to ONNX.
> L5: tf2onnx converts TensorFlow (tf-2.x), keras, tensorflow.js and tflite models to ONNX via command
> L6: line or python api.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `55b70ce471ab` · [字段定义](../../DATASET.md)*
