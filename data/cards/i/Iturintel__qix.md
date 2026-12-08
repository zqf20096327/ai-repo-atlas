# Iturintel/qix

⭐ 105 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Iturintel/qix) · [官网](https://iturintel.github.io/qix/) · 组织维护

**按 GPU 逐层自调优的 LLM 推理服务引擎**

qix 是一个本地 LLM 推理服务引擎：`qix-serve` 启动时读取 GPU（NVML）与 checkpoint，自动选择并行布局、KV 缓存大小、CUDA graph 尺寸，并按 GPU 代际从 FlashInfer、FlashMLA、CUTLASS、DeepGEMM 及自研 CUDA/Triton 内核中逐层选择内核。调度器、分页 KV 管理与 HTTP 服务器以 C++ 实现，Python 仅运行模型前向。对外提供 OpenAI 兼容 API（流式、工具调用、结构化输出、/metrics）。限制：仅支持 Linux x86_64 与 NVIDIA GPU（Ampere 至 Blackwell Ultra），需 CUDA toolkit，服务器无认证与 TLS，README 自述为早期开源版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 启动时探测 GPU 与 checkpoint，自动生成 serving 配置，支持 --dry-run 打印方案
- 按 GPU 代际逐层选择内核：FlashInfer/FlashMLA/CUTLASS/DeepGEMM/自研 CUDA/Triton
- OpenAI 兼容 HTTP API：chat/completions、流式、工具调用、结构化输出、/metrics
- step loop（调度、分页 KV、批处理、HTTP、tokenizer）以 C++ 实现

## 适用场景

- 在 NVIDIA GPU 服务器上不经手工调参直接部署大模型推理服务
- 为编码 agent 场景提供高并发多轮对话的推理后端
- 运行 DeepSeek MLA、Qwen MoE、gpt-oss 等已支持架构的模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **qix** tunes itself to your GPU, layer by layer. One command, `qix-serve`, reads your GPUs and the checkpoint,
> L17: pass. A model starts with no hand-set flags, and existing clients connect over an OpenAI-compatible
> L22: > **Status.** Early open-source release, licensed under the Apache License 2.0. Each serving rule names

## 星数曲线

```mermaid
xychart-beta
    title "Iturintel/qix 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 94 --> 106
    line [95, 101, 105, 105]
```

2026-12-03 95 → 2026-12-08 105（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `931a84997263` · [字段定义](../../DATASET.md)*
