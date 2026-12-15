# Iturintel/qix

⭐ 111 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/Iturintel/qix) · [官网](https://iturintel.github.io/qix/) · 组织维护

**为开发者提供的自动按 GPU 调优的 LLM 推理服务引擎**

qix 是一个 LLM 推理引擎与服务命令行工具：`qix-serve` 启动时读取 GPU（NVML）与 checkpoint，自动选择并行布局、KV cache 尺寸、CUDA graph 与逐层内核（FlashInfer、FlashMLA、CUTLASS、DeepGEMM 及自有 CUDA/Triton 内核）。调度器、分页 KV 管理与 HTTP 服务器以 C++ 实现，Python 仅执行模型前向。对外提供 OpenAI 兼容 API，支持流式、工具调用与结构化输出，无认证与 TLS，需置于可信网络。当前为早期开源版本。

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

- 启动时自动探测 GPU 与 checkpoint，生成服务配置，`--dry-run` 可仅打印方案
- 逐 GPU 架构选择内核：FlashInfer、FlashMLA、CUTLASS、DeepGEMM 及自有 CUDA/Triton 内核
- OpenAI 兼容 HTTP API，支持流式、工具调用、结构化输出与 `/metrics`
- 支持 Llama、Qwen、DeepSeek、gpt-oss、Kimi 等模型家族及 bf16/FP8/FP4 等格式

## 适用场景

- 在自有 NVIDIA GPU 节点上不手工调参地部署大模型推理服务
- 用现有 OpenAI 客户端接入本地推理服务器
- 在不同 GPU 代际（Ampere 到 Blackwell）间复用同一部署命令

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **qix** tunes itself to your GPU, layer by layer. One command, `qix-serve`, reads your GPUs and the checkpoint,
> L17: pass. A model starts with no hand-set flags, and existing clients connect over an OpenAI-compatible
> L22: > **Status.** Early open-source release, licensed under the Apache License 2.0. Each serving rule names

## 星数曲线

```mermaid
xychart-beta
    title "Iturintel/qix 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15"]
    y-axis "stars" 94 --> 112
    line [95, 101, 105, 107, 109, 111, 111]
```

2026-12-03 95 → 2026-12-15 111（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `12c30e23b490` · [字段定义](../../DATASET.md)*
