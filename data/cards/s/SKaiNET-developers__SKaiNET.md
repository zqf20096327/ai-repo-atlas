# SKaiNET-developers/SKaiNET

⭐ 60 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/SKaiNET-developers/SKaiNET) · [官网](https://skainet-developers.github.io/SKaiNET/) · 组织维护

**Kotlin 多平台神经网络引擎：张量、DSL、编译器与本地后端**

SKaiNET 核心引擎是一个 Kotlin Multiplatform 库，提供张量运算、神经网络 DSL（sequential/dag）、反向传播 autograd、SGD/Adam 等优化器、模型编译器（StableHLO/MLIR 代码生成，IREE 可编译输出）以及 CPU/native 执行后端。同一代码运行于 JVM、Android、iOS、macOS、Linux、浏览器与 WASI。支持 GGUF/ONNX/SafeTensors 读取、MNIST/CIFAR-10 等内置数据集加载器与训练检查点。LLM 推理不在本仓库，位于独立的 SKaiNET-transformers 仓库。安装通过 Maven Central/Gradle BOM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Kotlin DSL 定义一次，eager 执行或编译为 StableHLO/MLIR 两种路径
- GGUF 全量 ggml 1.0 量化类型读取，与 llama.cpp 位一致
- ONNX 导入 94 个算子，其中 87 个对照 ONNX Runtime 校验
- 目标平台覆盖 JVM/Android/iOS/macOS/Linux/JS/WASM/WASI

## 适用场景

- 在 Kotlin 或 Java 项目中构建和训练神经网络
- 在 Android/iOS 等端侧设备上本地运行模型
- 将模型导出为 MLIR/IREE 以部署到原生与边缘环境
- 从 GGUF/ONNX/SafeTensors 文件读取模型权重

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L17: Build, train and run neural networks in Kotlin and Java. SKaiNET is a Kotlin
> L96: This repository is the general core: tensors and networks, and nothing about a particular kind of model or data. Wo

## 星数曲线

```mermaid
xychart-beta
    title "SKaiNET-developers/SKaiNET 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-17", "2026-12-24"]
    y-axis "stars" 58 --> 61
    line [59, 60, 60]
```

2026-11-25 59 → 2026-12-24 60（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bf1e741181ce` · [字段定义](../../DATASET.md)*
