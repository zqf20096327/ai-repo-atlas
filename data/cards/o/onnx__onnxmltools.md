# onnx/onnxmltools

⭐ 1,179 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/onnx/onnxmltools) · [官网](https://onnx.ai) · 组织维护

**将多框架训练好的模型转换为 ONNX 格式的 Python 转换库**

ONNXMLTools 提供将 LightGBM、XGBoost、CatBoost、Core ML、H2O、libsvm、Spark ML、scikit-learn、TensorFlow/Keras 等工具包训练的模型转换为 ONNX 格式的转换器，输出 onnx.ModelProto，可指定 target_opset；部分转换器封装 skl2onnx 与 tf2onnx。转换后的模型可交由 ONNX Runtime 等运行时做推理。转换器通过 onnx.checker 校验结构但不保证预测等价，README 建议部署前在代表性数据上比对。开发版要求 Python 3.11+，ONNX 1.14.1+。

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

- 支持 LightGBM/XGBoost/CatBoost/Core ML/H2O/libsvm/Spark ML/scikit-learn/TensorFlow/Keras 的转换器
- 转换输出 onnx.ModelProto，可通过 initial_types 描述输入名称、类型与形状，支持可变 batch
- 直接实现的转换器支持默认 ONNX domain 至 opset 15，可设置较低 target_opset 适配旧运行时
- 封装 skl2onnx（convert_sklearn）与 tf2onnx（convert_tensorflow/convert_keras）

## 适用场景

- 把 scikit-learn/LightGBM 等训练的模型转成 ONNX 供部署推理
- 跨平台迁移已有机器学习模型到 ONNX Runtime 运行
- 需要控制目标 opset 版本以兼容旧推理运行时

## 场景标签

 · 领域:机器学习基础设施/模型互操作

## 证据(README 行号)

> L11: Convert trained machine learning models to ONNX for portable
> L79: |scikit-learn|`convert_sklearn`|Wraps skl2onnx.|

## 星数曲线

```mermaid
xychart-beta
    title "onnx/onnxmltools 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-16", "2026-11-29"]
    y-axis "stars" 1173 --> 1180
    line [1174, 1175, 1176, 1174, 1176, 1177, 1179, 1179]
```

2026-10-27 1,174 → 2026-11-29 1,179（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `21810a0e8d2a` · [字段定义](../../DATASET.md)*
