# SKaiNET-developers/SKaiNET

⭐ 61 · Kotlin · MIT · 推送 2027-01-01 · [GitHub](https://github.com/SKaiNET-developers/SKaiNET) · [官网](https://skainet-developers.github.io/SKaiNET/) · 组织维护

**Kotlin 多平台神经网络引擎：在设备端构建与运行 AI 模型**

SKaiNET Core 是一个 Kotlin Multiplatform 库，提供张量运算、神经网络 DSL（Sequential/DAG）、自动微分、模型编译器（MLIR/StableHLO→IREE）与 CPU/native 后端，面向 JVM、Android、iOS、macOS、Linux、浏览器与 WASI。同一 DSL 定义可通过捕获为 ComputeGraph 后编译导出或直接 eager 执行，无需重写。通过 GGUF/SafeTensors 读取模型权重，覆盖全部 ggml 量化类型。核心不涉及具体模型类型，语言模型（Llama/Qwen/Gemma/GGUF 对话）由配套的 SKaiNET-transformers 提供。当前处于 beta 阶段，模型加载器为 alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Kotlin/Java 编写并训练神经网络，跨 JVM/Android/iOS/macOS/Linux/浏览器/WASI
- DSL 定义一次：eager 执行或经 StableHLO/MLIR 编译到 native/edge 目标
- GGUF 流式读取，覆盖全部 ggml 量化类型，与 llama.cpp 位级一致解码
- 内置 TurboQuant 向量压缩与 2-4 位嵌入索引（turbovec 文件兼容）

## 适用场景

- 在 Android/iOS 设备上本地运行 GGUF 语言模型
- 用 Kotlin DSL 构建并训练自定义神经网络
- 将模型编译为 MLIR/IREE 用于边缘或加速器部署
- 读取与解析 4 位以下量化的模型权重

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L18: Build, train and run neural networks in Kotlin and Java. SKaiNET is a Kotlin
> L38: > this repository is the engine underneath it (tensors, NN DSL, compiler, CPU/native
> L132: This repository is the general core: tensors and networks, and nothing about a particular kind of model or data. W

## 星数曲线

```mermaid
xychart-beta
    title "SKaiNET-developers/SKaiNET 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-17", "2026-12-30", "2027-01-02"]
    y-axis "stars" 58 --> 62
    line [59, 60, 61, 61]
```

2026-12-04 59 → 2027-01-02 61（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3cc1b4cfea84` · [字段定义](../../DATASET.md)*
