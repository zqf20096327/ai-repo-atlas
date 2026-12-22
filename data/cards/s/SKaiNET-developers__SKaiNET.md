# SKaiNET-developers/SKaiNET

⭐ 60 · Kotlin · MIT · 推送 2026-12-21 · [GitHub](https://github.com/SKaiNET-developers/SKaiNET) · [官网](https://skainet-developers.github.io/SKaiNET/) · 组织维护

**面向 Kotlin 开发者的多平台本地 AI 框架引擎**

SKaiNET 是一个 Kotlin Multiplatform AI 框架的核心引擎仓库，提供张量运算、神经网络 DSL、自动求导与训练循环，目标平台覆盖 JVM、macOS Native、JS 与 WASM。模型在 Kotlin DSL 中定义一次后，可经急切执行或编译路径运行：StableHLO/MLIR 生成 IREE 兼容代码、Arduino/C99 生成静态内存分配的 C 代码、Minerva 打包安全 MCU 部署 bundles。数据 I/O 支持 GGUF/ONNX/SafeTensors 等格式，通过 Gradle/Maven Central 以 sk.ainet 系列构件分发，LLM 推理能力位于独立的 SKaiNET-transformers 仓库。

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

- Kotlin DSL 定义模型，急切执行与 StableHLO/MLIR、Arduino/C99、Minerva 多条编译后端共享同一图
- GGUF 流式读取覆盖全部 ggml 1.0 量化类型，与 llama.cpp 位级一致
- 支持 JVM/macOS Native/JS/WASM 多平台，附带一等 Java 支持
- TurboQuant 向量索引以 2-4 bit 存储嵌入并按内积检索，文件兼容 Rust turbovec

## 适用场景

- 在 JVM 项目中用 Kotlin DSL 搭建并训练神经网络
- 将训练好的模型导出为 C99/Arduino 代码部署到边缘设备
- 加载本地 GGUF 模型配合 SKaiNET-transformers 做推理
- 把静态 MLP 图导出为安全 MCU 部署包

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L17: SKaiNET is a Kotlin Multiplatform AI framework. New here? Choose the path that
> L35: > this repository is the engine underneath it (tensors, NN DSL, compiler, CPU/native
> L93: SKaiNET is a modular ecosystem. While this repository contains the core engine, specialized high-level libraries ar

## 星数曲线

```mermaid
xychart-beta
    title "SKaiNET-developers/SKaiNET 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-17", "2026-12-22"]
    y-axis "stars" 58 --> 61
    line [59, 60, 60]
```

2026-11-23 59 → 2026-12-22 60（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `280078b023c2` · [字段定义](../../DATASET.md)*
