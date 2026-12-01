# robertknight/rten

⭐ 376 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/robertknight/rten) · 个人维护

**面向 Rust 开发者的 ONNX 模型推理运行时**

RTen 是一个用 Rust 编写的机器学习推理运行时，读取 ONNX 格式模型，将在 PyTorch 等 Python 框架中训练的模型运行于 Rust 应用。仅支持 CPU 推理，通过 AVX2/AVX-512/Arm Neon/WebAssembly SIMD 提供 SIMD 支持，默认多线程并可通过配置调整。提供 f32 与 int8 权重支持（f16 加载时升为 f32），附带常用领域的前/后处理库，并支持 Python 绑定、WebAssembly API 与 C API。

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

- 读取 ONNX 模型并在 Rust 中运行推理
- 纯 Rust 实现，全部依赖亦为 Rust，简化构建与部署
- CPU 推理支持 AVX2/AVX-512/Arm Neon/WASM SIMD，多线程可配置
- 提供 rten CLI、Python 绑定、WebAssembly API 与 C API

## 适用场景

- 把 PyTorch 训练的模型部署到 Rust 应用中运行
- 在浏览器中通过 WebAssembly 运行 ONNX 模型
- 用 CLI 检查 ONNX 模型兼容性并测量性能
- 从 C 或其他可调用 C 的语言使用 RTen

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4: RTen (the _Rust Tensor engine_) † is a machine learning runtime. It supports
> L17: - Provide a (relatively) small and efficient neural network runtime that makes

## 星数曲线

```mermaid
xychart-beta
    title "robertknight/rten 星数(近 18 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-01"]
    y-axis "stars" 345 --> 378
    line [349, 351, 355, 347, 360, 362, 363, 364, 366, 367, 369, 372, 371, 372, 374, 375, 376, 376]
```

2026-10-29 349 → 2026-12-01 376（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `fa361d8ddfaa` · [字段定义](../../DATASET.md)*
