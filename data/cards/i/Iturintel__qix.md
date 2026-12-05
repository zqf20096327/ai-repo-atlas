# Iturintel/qix

⭐ 101 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/Iturintel/qix) · [官网](https://iturintel.github.io/qix/) · 组织维护

**面向 NVIDIA GPU 用户的自调优 LLM 推理引擎**

qix 是一个 LLM 推理引擎：启动时通过 NVML 读取 GPU 并解析 checkpoint，自动选择并行布局、KV cache 大小、CUDA graph 与逐层 kernel（FlashInfer/FlashMLA/CUTLASS/DeepGEMM 及自研 CUDA/Triton kernel），无需手动调参，提供 --dry-run 预演。步骤循环（调度器、paged KV、批处理、HTTP server、tokenizer）以 C++ 实现，Python 仅运行模型前向。对外提供 OpenAI 兼容 API，支持流式、工具调用与结构化输出。要求 Linux x86_64、NVIDIA GPU、含 nvcc 的 CUDA 工具链、Python 3.10/3.12，无认证与 TLS。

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

- 启动时按 GPU 与 checkpoint 自动推导并行布局、KV pool、批限制与 CUDA graph 尺寸，--dry-run 可打印计划
- 逐 GPU 代际选择 kernel：FlashInfer、FlashMLA、CUTLASS、DeepGEMM 及自有 CUDA/Triton kernel
- 步骤循环以 C++ 实现，Python 仅承载模型前向
- OpenAI 兼容 HTTP API，支持流式、工具调用、结构化输出与 /metrics

## 适用场景

- 在 NVIDIA GPU 上部署开源大模型推理服务
- 不想手动调参、希望引擎自动适配 GPU 的场景
- 接入现有 OpenAI 兼容客户端的部署环境

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **qix** tunes itself to your GPU, layer by layer. One command, `qix-serve`, reads your GPUs and the checkpoint,
> L9: pass. A model starts with no hand-set flags, and existing clients connect over an OpenAI-compatible
> L14: > **Status.** Early open-source release, licensed under the Apache License 2.0. Each serving rule names

## 星数曲线

```mermaid
xychart-beta
    title "Iturintel/qix 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 94 --> 102
    line [95, 101]
```

2026-12-03 95 → 2026-12-05 101（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `0f0c56ee494e` · [字段定义](../../DATASET.md)*
