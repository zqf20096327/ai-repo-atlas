# SKaiNET-developers/SKaiNET

⭐ 60 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/SKaiNET-developers/SKaiNET) · [官网](https://skainet-developers.github.io/SKaiNET/) · 组织维护

**Kotlin 多平台神经网络引擎：本地构建训练与运行 AI 模型**

SKaiNET Core 是 Kotlin Multiplatform 编写的神经网络引擎库：提供张量运算、Sequential/DAG 网络 DSL、自动微分与优化器、模型编译器（MLIR/StableHLO）及 CPU/native 后端，同一份代码可运行于 JVM、Android、iOS/macOS、Linux、浏览器与 WASI。支持从 GGUF/SafeTensors/ONNX 读取权重，低比特量化类型解码与 llama.cpp 位级一致；LLM 推理、视觉、音频等具体模型放在独立的生态仓库，本仓库只含通用内核。经 Maven Central 分发，含 Phoronix 兼容基准程序。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Kotlin/Java DSL 定义一次模型，可 eager 执行或编译为 StableHLO/MLIR（IREE 可编译）
- GGUF 流式读取覆盖全部 ggml 1.0 量化类型，解码与 llama.cpp 位级一致
- 自动微分引擎、SGD/Adam/AdamW 优化器与 Dense/Conv/Pool/BN/KAN 等层
- TurboQuant 2-4 位向量索引与压缩编码器

## 适用场景

- 用 Kotlin 在 JVM 或 Android 上训练并部署神经网络
- 在设备端/边缘目标运行由 DSL 导出的模型图
- 从 GGUF 文件读取量化权重与词表供本地推理使用

## 场景标签

`推理引擎` `模型量化` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L17: Build, train and run neural networks in Kotlin and Java. SKaiNET is a Kotlin
> L178: SKaiNET is built around one path: **a model is defined once in the Kotlin DSL,
> L232: - Autograd engine with reverse-mode gradients, SGD and Adam/AdamW optimizers

## 星数曲线

```mermaid
xychart-beta
    title "SKaiNET-developers/SKaiNET 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-17", "2026-12-25"]
    y-axis "stars" 58 --> 61
    line [59, 60, 60]
```

2026-11-26 59 → 2026-12-25 60（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `681b3c6906a9` · [字段定义](../../DATASET.md)*
