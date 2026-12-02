# SKaiNET-developers/SKaiNET

⭐ 59 · Kotlin · MIT · 推送 2026-11-30 · [GitHub](https://github.com/SKaiNET-developers/SKaiNET) · [官网](https://skainet-developers.github.io/SKaiNET/) · 组织维护

**Kotlin Multiplatform AI 框架：张量引擎+NN DSL+编译导出**

SKaiNET 是一个基于 Kotlin Multiplatform 的 AI 框架核心引擎，提供张量运算、神经网络 DSL（Sequential/DAG）、自动求导与 SGD/Adam 优化器，以及 GGUF/SafeTensors/ONNX 读写。模型在 Kotlin DSL 中定义一次后，可选择 JVM 直接执行，或经 StableHLO/MLIR（IREE）、Arduino/C99、Minerva 安全 MCU 三类代码生成后端导出到原生与边缘目标。LLM 推理（Llama、Qwen、Gemma、BERT 嵌入等）位于独立的 SKaiNET-transformers 仓库，通过 Maven Central 的 BOM 引入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 DSL 模型支持 eager 执行与多后端编译导出（MLIR/IREE、C99/Arduino、Minerva）
- GGUF 流式读取，覆盖全部 ggml 1.0 量化类型，解码与 llama.cpp 位一致
- TurboQuant 运行时 KV-cache 压缩（4-bit 约 8 倍）用于长上下文 LLM 推理
- 支持 JVM/macOS Native/JS/WASM 多目标，附带 Java 支持与 Phoronix 兼容基准程序

## 适用场景

- 在 JVM 项目中用 Kotlin DSL 构建并训练神经网络
- 将训练好的模型导出为 C99/Arduino 库部署到微控制器
- 在 Kotlin 多平台应用中加载并运行本地 GGUF 模型
- 将图导出为 MLIR StableHLO 进入 IREE 编译流程

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L17: SKaiNET is a Kotlin Multiplatform AI framework. New here? Choose the path that
> L35: > this repository is the engine underneath it (tensors, NN DSL, compiler, CPU/native
> L152: SKaiNET is built around one path: **a model is defined once in the Kotlin DSL,

## 星数曲线

```mermaid
xychart-beta
    title "SKaiNET-developers/SKaiNET 星数(近 6 点)"
    x-axis ["2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-12-02"]
    y-axis "stars" 56 --> 60
    line [57, 58, 57, 58, 59, 59]
```

2026-10-30 57 → 2026-12-02 59（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5b0c2e893b19` · [字段定义](../../DATASET.md)*
