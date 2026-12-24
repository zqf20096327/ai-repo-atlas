# SKaiNET-developers/SKaiNET

⭐ 60 · Kotlin · MIT · 推送 2026-12-23 · [GitHub](https://github.com/SKaiNET-developers/SKaiNET) · [官网](https://skainet-developers.github.io/SKaiNET/) · 组织维护

**Kotlin 多平台 AI 框架：端上构建和运行模型**

SKaiNET 是一个 Kotlin Multiplatform 的 AI 框架核心引擎，提供张量运算、神经网络 DSL、模型编译器与 CPU/native 后端，支持定义一次模型后经编译（StableHLO/MLIR→IREE）或即时执行两种路径运行。支持 GGUF/SafeTensors/ONNX 读取、4-bit/三元等量化权重加载、自动求导训练与量化向量索引。面向 JVM、macOS、JS、WASM 多平台目标，经 Maven Central 分发，并提供 Java 支持与 Phoronix 兼容基准程序。LLM 推理在独立的 SKaiNET-transformers 仓库。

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

- Kotlin DSL 定义模型，编译（StableHLO/MLIR→IREE）或 eager 执行同一图
- GGUF 完整 ggml 1.0 量化类型覆盖，与 llama.cpp 位级一致
- Kotlin Multiplatform：JVM、macOS Native、JS、WASM 目标
- TurboQuant 量化向量索引（2-4 bit 嵌入，与 Rust turbovec 文件兼容）

## 适用场景

- 在 JVM/Android 等平台用 Kotlin 构建和训练神经网络
- 在设备端加载并运行本地 GGUF 模型
- 通过 StableHLO/IREE 把模型导出到 native/edge 目标
- 用低比特嵌入做向量检索

## 场景标签

`向量数据库` `推理引擎` `模型量化` `模型训练` · 领域:知识与检索

## 证据(README 行号)

> L17: SKaiNET is a Kotlin Multiplatform AI framework. New here? Choose the path that
> L34: > this repository is the engine underneath it (tensors, NN DSL, compiler, CPU/native
> L152: SKaiNET is built around one path: **a model is defined once in the Kotlin DSL,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9ed30d691e0b` · [字段定义](../../DATASET.md)*
