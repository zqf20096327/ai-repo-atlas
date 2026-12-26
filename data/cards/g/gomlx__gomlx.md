# gomlx/gomlx

⭐ 1,725 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/gomlx/gomlx) · 组织维护

**Go 语言的加速机器学习与数学框架**

面向 Go 开发者的机器学习与通用数学库，用于训练、微调、修改与组合模型，可读取 HuggingFace 上的模型。提供可微分算子、训练时指标绘图工具，通过统一 backend API 在多种后端上执行计算：纯 Go 后端（可编译到 WASM）、基于 OpenXLA 的 xla 后端（JIT 编译到 CPU/GPU/TPU，支持 Shardy 分布式执行）、基于 ONNX Runtime 的 onnx 后端，以及实验性的纯 Go CUDA 后端与 Apple mps/mlx 后端。含 LoRA/PEFT 微调支持与性能分析工具，提供多个训练与推理示例（Gemma、GPT-2、BERT-NER、SAM2 等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 backend API，含纯 Go（可编译 WASM）、xla、onnx、cuda、mps/mlx 多种执行后端
- 支持读取 HuggingFace 模型并训练/微调，内置 PEFT/LoRA 适配器注入
- 支持多 TPU/GPU 分布式执行（XLA Shardy）
- 内置性能分析，可导出 pprof 与 Perfetto 时间线

## 适用场景

- 在 Go 项目中训练或微调机器学习模型
- 在浏览器 WASM 环境中运行模型推理
- 在 Apple Silicon 或 NVIDIA GPU 上加速 Go 程序中的模型执行

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L20: **GoMLX** is an easy-to-use set of Machine Learning and generic math libraries and tools.
> L28: It defines a common "backend" API to run models. It includes a pure Go backend that is portable and also runs in WA
> L130: GoMLX is a friendly "intermediary ML API", that hosts a common API and a library

## 星数曲线

```mermaid
xychart-beta
    title "gomlx/gomlx 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1688 --> 1728
    line [1691, 1692, 1695, 1697, 1696, 1698, 1700, 1704, 1705, 1707, 1709, 1713, 1714, 1713, 1714, 1717, 1719, 1720, 1722, 1724, 1725]
```

2026-11-27 1,691 → 2026-12-26 1,725（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `095112aa7ba9` · [字段定义](../../DATASET.md)*
