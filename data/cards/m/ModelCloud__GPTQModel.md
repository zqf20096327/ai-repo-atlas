# ModelCloud/GPTQModel

⭐ 1,323 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**面向开发者的 LLM 量化压缩工具包，支持多硬件加速**

GPTQModel 是一个可扩展的 LLM 量化平台，提供模型压缩、评估与运行能力，覆盖 GPU、加速器与 CPU。支持多种量化格式（GPTQ、AWQ、NVFP4、SINQ、TWLA、Tetra 等），提供校准配置、断点续跑、检查点打包为 GGUF 单文件（package API）、KV 缓存量化等机制。安装方式为 PyPI；7.x 版本起内置独立 PyTorch 运行时，可不依赖 Transformers 安装运行，但各模型的覆盖范围因架构与操作而异。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多后端量化格式：GPTQ、AWQ、NVFP4、SINQ、TWLA、Tetra、LLVQ、FTQ 等
- package() API 将量化检查点打包为单文件 GGUF（llama.cpp 字节级一致）
- 硬件覆盖 Nvidia CUDA、AMD ROCm、Apple Metal/MLX、CPU，并提供校准与断点恢复机制
- Standalone PyTorch 模式支持不安装 Transformers 进行量化与推理

## 适用场景

- 把大模型量化到低比特以减少显存占用
- 在 AMD/Apple/Intel 等非 CUDA 硬件上运行量化模型
- 量化后评估困惑度等指标并生成可分发检查点

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: GPT-QModel — LLM quantization
> L4:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L27: - **Standalone PyTorch** now owns generation, continuous batching, paged KV caches, tokenizer and processor loading

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 20 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28"]
    y-axis "stars" 1294 --> 1325
    line [1296, 1298, 1297, 1299, 1303, 1305, 1306, 1307, 1308, 1309, 1311, 1313, 1315, 1317, 1318, 1319, 1321, 1322, 1323, 1323]
```

2026-11-29 1,296 → 2026-12-28 1,323（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `900673cf18ae` · [字段定义](../../DATASET.md)*
