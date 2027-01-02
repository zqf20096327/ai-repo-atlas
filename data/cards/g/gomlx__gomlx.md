# gomlx/gomlx

⭐ 1,726 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/gomlx/gomlx) · 个人维护

**Go 语言的加速机器学习框架：训练、微调、运行模型**

GoMLX 提供一组机器学习与通用数学库和工具，可在 Go 中训练、微调、修改与组合模型，并读取 HuggingFace 模型。它定义统一的后端 API，包含纯 Go 后端（可在浏览器 WASM 中运行）以及基于 OpenXLA 的 xla 后端（JIT 编译到 CPU/GPU/TPU，支持 Shardy 分布式执行），另有 onnx、cuda、mps、mlx 等后端，通过 GOMLX_BACKEND 环境变量选择。提供可微分算子、训练指标绘图 UI、PEFT/LoRA 微调与性能剖析工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一后端 API：xla、纯 Go、onnx、cuda、mps、mlx 共 6 种实现，运行时自动选择或环境变量指定
- 纯 Go CUDA 后端零 CGo、零构建期 CUDA Toolkit，动态加载驱动 API 与 cuBLAS
- 内置 PEFT/LoRA 微调：import 即注入适配器，支持多命名适配器切换
- 内置 Profiling：导出 pprof 与 Perfetto 时间线，支持多后端逐算子计时

## 适用场景

- 在 Go 项目中训练和微调机器学习模型
- 在浏览器中通过 WASM 运行模型推理
- 读取 HuggingFace 上的 LLM 与视觉模型并在本地 GPU 运行
- 实验新的优化器、正则化器等非传统想法

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L20: **GoMLX** is an easy-to-use set of Machine Learning and generic math libraries and tools.
> L28: It defines a common "backend" API to run models. It includes a pure Go backend that is portable and also runs in WA
> L131: GoMLX is a friendly "intermediary ML API", that hosts a common API and a library

## 星数曲线

```mermaid
xychart-beta
    title "gomlx/gomlx 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 1696 --> 1727
    line [1698, 1700, 1704, 1705, 1707, 1709, 1713, 1714, 1713, 1714, 1717, 1719, 1720, 1722, 1724, 1725, 1725]
```

2026-12-03 1,698 → 2027-01-02 1,725（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `8b6a4bcfd9f1` · [字段定义](../../DATASET.md)*
