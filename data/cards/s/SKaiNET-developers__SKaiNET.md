# SKaiNET-developers/SKaiNET

⭐ 59 · Kotlin · MIT · 推送 2026-12-05 · [GitHub](https://github.com/SKaiNET-developers/SKaiNET) · [官网](https://skainet-developers.github.io/SKaiNET/) · 组织维护

**Kotlin Multiplatform 本地 AI 框架：张量/NN DSL/编译导出**

SKaiNET 是一个 Kotlin Multiplatform AI 框架仓库，提供张量运算、神经网络 DSL（Sequential/DAG）、反向传播自动微分引擎与 GGUF/SafeTensors/ONNX 读取。模型可用 DSL 定义一次后按两条路径运行：JVM 上的 eager 执行，或经代码生成后端导出为 StableHLO/MLIR（IREE）、Arduino/C99、Minerva 安全 MCU 包。本仓库是底层引擎，LLM 推理（Llama/Qwen/Gemma 等 GGUF 模型）在独立的 SKaiNET-transformers 仓库中。安装方式为 Gradle/Maven 依赖（BOM），支持 JVM、macOS Native、JS、WASM 目标。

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

- Kotlin DSL 定义模型，同一张量图可编译或 eager 执行
- 三种代码生成后端：StableHLO/MLIR（IREE）、Arduino/C99、Minerva 安全 MCU 导出
- GGUF 流式读取，覆盖 ggml 1.0 全部量化类型，与 llama.cpp 位一致
- Kotlin Multiplatform：JVM、macOS Native、JS、WASM 目标，含 Java 支持

## 适用场景

- 在 JVM/Kotlin 项目中构建并训练小型神经网络
- 把训练好的模型导出为独立 C99 代码部署到 Arduino
- 在微控制器上部署静态 MLP 做安全 MCU 推理
- 用 Kotlin 读取并处理 GGUF/SafeTensors/ONNX 模型文件

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: SKaiNET is a Kotlin Multiplatform AI framework. New here? Choose the path that
> L152: SKaiNET is built around one path: **a model is defined once in the Kotlin DSL,
> L161:  - **StableHLO / MLIR** (`HloGenerator`) → IREE-compilable, for native / edge /

## 星数曲线

```mermaid
xychart-beta
    title "SKaiNET-developers/SKaiNET 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-12-07"]
    y-axis "stars" 56 --> 60
    line [57, 58, 59, 59]
```

2026-11-07 57 → 2026-12-07 59（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `52f5d5b556f6` · [字段定义](../../DATASET.md)*
