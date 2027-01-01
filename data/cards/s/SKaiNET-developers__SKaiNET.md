# SKaiNET-developers/SKaiNET

⭐ 61 · Kotlin · MIT · 推送 2026-12-30 · [GitHub](https://github.com/SKaiNET-developers/SKaiNET) · [官网](https://skainet-developers.github.io/SKaiNET/) · 组织维护

**Kotlin Multiplatform 神经网络引擎：张量、DSL、编译器与 CPU 后端**

SKaiNET Core 是 Kotlin Multiplatform 库，提供张量运算、神经网络 DSL（sequential/dag）、自动微分与 SGD/AdamW 优化器、模型编译器（MLIR/StableHLO 生成）及 CPU/eager 后端。同一 DSL 模型可立即执行或捕获为 ComputeGraph 后经代码生成后端编译；JVM 上以 eager 执行为主路径。支持 GGUF/ONNX/SafeTensors 读取、内置 MNIST 等数据集加载器，目标覆盖 JVM、Android、iOS、macOS、Linux、浏览器与 WASI。LLM 推理（Llama/Qwen/Gemma/GGUF 聊天）在姊妹仓库 SKaiNET-transformers 中，本仓库是其底层引擎。当前状态为 beta。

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

- Kotlin DSL 定义模型，同一图可 eager 执行或经 StableHLO/MLIR 编译
- GGUF 流式读取，完整 ggml 1.0 量化类型覆盖，与 llama.cpp 位级一致
- TurboQuant 运行时向量压缩编码（3/4/8 位量化、位打包）与 2-4 位向量索引
- 目标平台覆盖 JVM、macOS、JS、WASM，微控制器后端在 SKaiNET-labs 孵化

## 适用场景

- 在 Kotlin/Java 中构建并训练神经网络
- 读取 GGUF 模型权重并加载分词器词表
- 将 Kotlin DSL 模型导出为 MLIR/IREE 兼容图用于原生或边缘部署

## 场景标签

`推理引擎` `模型量化` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L18: Build, train and run neural networks in Kotlin and Java. SKaiNET is a Kotlin
> L38: > this repository is the engine underneath it (tensors, NN DSL, compiler, CPU/native
> L205:  accelerator targets and the wider MLIR ecosystem. This is the backend in core.

## 星数曲线

```mermaid
xychart-beta
    title "SKaiNET-developers/SKaiNET 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-17", "2026-12-30", "2027-01-01"]
    y-axis "stars" 58 --> 62
    line [59, 60, 61, 61]
```

2026-12-03 59 → 2027-01-01 61（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `35ad6d790592` · [字段定义](../../DATASET.md)*
