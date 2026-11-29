# robertknight/rten

⭐ 375 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/robertknight/rten) · 个人维护

**Rust 开发者的 ONNX 模型推理运行时**

RTen（Rust Tensor engine）是用 Rust 编写的机器学习运行时，读取 ONNX 格式模型，将在 PyTorch 等 Python 框架中训练好的模型运行在 Rust 应用里。支持大多数标准 ONNX 算子及部分 ONNX Runtime contrib 算子，支持 f32 与 int8 权重（f16 加载时转为 f32）。目前仅支持 CPU 推理，支持 AVX2/AVX-512/Arm Neon/WebAssembly SIMD，多线程默认按物理核心数。提供 Rust、Python（numpy 数组接口）、JavaScript/WebAssembly 三种使用方式，附带预处理/后处理支持库与模型检查 CLI。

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

- 读取 ONNX 模型并在 Rust 中推理，全部依赖为 Rust 实现
- 仅 CPU 推理，支持 AVX2/AVX-512/Arm Neon/WebAssembly SIMD
- 提供 Rust、Python 绑定、JavaScript WebAssembly API 三种接入方式
- rten-cli 可检查模型并用随机输入测试兼容性与性能

## 适用场景

- 把 PyTorch 训练的模型部署到 Rust 应用中运行
- 在浏览器中通过 WebAssembly 运行 ONNX 模型
- 从 Python 导出模型后进行本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4: RTen (the _Rust Tensor engine_) † is a machine learning runtime. It supports
> L5: models in ONNX format. RTen enables you to take machine
> L17: - Provide a (relatively) small and efficient neural network runtime that makes

## 星数曲线

```mermaid
xychart-beta
    title "robertknight/rten 星数(近 18 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 345 --> 377
    line [348, 349, 351, 355, 347, 360, 362, 363, 364, 366, 367, 369, 372, 371, 372, 374, 375, 375]
```

2026-10-27 348 → 2026-11-29 375（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a181cd179c02` · [字段定义](../../DATASET.md)*
