# TheApathy/flux-engine

⭐ 22 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/TheApathy/flux-engine) · [官网](https://theapathy.github.io/flux-engine/) · 个人维护

**面向 Blackwell GPU 的 Rust+CUDA LLM 推理引擎，提供 OpenAI/Anthropic 兼容 API**

以 Rust 编写、内置 Blackwell CUDA/PTX 内核的 LLM 推理服务，推理二进制无 Python 依赖。暴露 OpenAI、Anthropic 兼容端点与 Ollama 模型发现接口，支持 GB10（DGX Spark）、SM120 离散显卡、Apple Silicon Metal 等后端，覆盖 NVFP4/FP8/BF16 量化、DFlash2 投机解码、多模型共驻一端口、radix 前缀缓存、结构化输出、Prometheus 指标等。附带 Z3 形式化校验与签名供应链流程。面向拥有对应 NVIDIA 硬件的本地推理部署者；README 主要给出基准数据，安装细节在 GETTING_STARTED 等文档中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Anthropic 兼容 API 与 Ollama 发现端点，支持 SSE 流式与 continuous batching
- 针对 GB10(sm_121a)、SM120、SM103、Apple Silicon Metal 4、Slang/Vulkan/WebGPU 的多后端内核
- NVFP4/FP8/BF16 量化、DFlash2/MTP 投机解码、1M 上下文（YaRN）
- 单端口多模型共驻，Z3 形式化校验与 SLSA/Cosign 签名供应链

## 适用场景

- 在 DGX Spark 或 RTX PRO 6000 上本地运行量化 LLM 服务
- 为需要 OpenAI 或 Anthropic 兼容接口的客户端提供本地推理后端
- 在单端口下同时托管并动态加载/卸载多个模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Self-contained Rust + custom Blackwell CUDA/PTX LLM inference server.
> L6:  Zero Python in the inference binary · OpenAI &amp; Anthropic-compatible API (+ Ollama discovery) · Formally checked
> L21: - **Native Rust + Blackwell CUDA/PTX + Typed Multi-Backend Kernels:** Single native inference binary (`flux-server`

## 星数曲线

```mermaid
xychart-beta
    title "TheApathy/flux-engine 星数(近 14 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 24
    line [4, 6, 10, 13, 15, 17, 18, 19, 20, 21, 22, 23, 22, 22]
```

2026-12-06 4 → 2027-01-01 22（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `92d5e4c42c5f` · [字段定义](../../DATASET.md)*
