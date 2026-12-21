# exabrial/petrify

⭐ 22 · Java · EUPL-1.2 · 推送 2026-12-06 · [GitHub](https://github.com/exabrial/petrify) · 个人维护

**把 ONNX/LightGBM/scikit-learn 树模型编译成 JVM 字节码的工具**

面向 JVM 平台的机器学习模型编译器：读取 ONNX、LightGBM 原生文本或 scikit-learn JSON 格式的树集成与线性模型，将模型编码为等价的无状态 JVM 字节码类，编译产物仅需 petrify-model 接口作为运行时依赖，无解释器、无 JNI。支持 F32/F64 两种精度模式，可运行时编译或通过 petrify-maven-plugin 在构建期预编译。限制：仅支持整数类别标签，SVM 算子尚在规划中，编译器需 JDK 25。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | EUPL-1.2 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型编译为无状态 JVM 字节码，运行时仅需 petrify-model 接口依赖
- 支持 ONNX 树集成/线性模型、LightGBM 原生文本与 scikit-learn JSON 三种导入格式
- F64 模式下 LightGBM 输出与官方 C/C++ 运行时位一致
- 提供 Maven 插件在构建期预编译模型到 jar

## 适用场景

- 将 XGBoost/LightGBM 模型部署到无重型运行时依赖的 Java 服务
- 对推理延迟敏感的 JVM 应用嵌入编译后的预测类
- 用 Maven 插件在构建流水线中把模型打包进 jar

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: Petrify is a ultralight machine learning model compiler for the the JVM. It reads your model from an ONNX, LightGBM
> L26: No interpretation, no JNI, no giant runtime, no massive list of dependencies, no array traversal, no pointer chasin

## 星数曲线

```mermaid
xychart-beta
    title "exabrial/petrify 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 19 --> 23
    line [20, 22, 22]
```

2026-11-22 20 → 2026-12-21 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2a039f7b167b` · [字段定义](../../DATASET.md)*
