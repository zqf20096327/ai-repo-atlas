# xorbitsai/inference

⭐ 9,686 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/xorbitsai/inference) · [官网](https://inference.readthedocs.io) · 组织维护 · 中文 README

**开源分布式推理平台：部署并运行语言/视觉/音视频模型**

Xinference 是开源分布式推理平台，内置 300+ 语言、视觉、嵌入、重排、图像、音频、视频模型，支持注册自定义模型（含 Flexible 类型的传统 ML 模型）。可选 vLLM、SGLang、TRT-LLM、Transformers、llama.cpp、MLX 等引擎，覆盖 CPU、GPU、Apple Silicon 及 MLU 硬件；支持单机到多 worker 分布式部署及 prefill/decode 分离。通过 Web UI、CLI、Python SDK 管理部署，以 OpenAI/Anthropic 兼容端点提供推理服务。Apache 2.0 许可，另有企业版与云托管形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 300+ 内置模型目录，含语言/视觉/嵌入/重排/图像/音频/视频
- 多引擎选择：vLLM、SGLang、TRT-LLM、Transformers、llama.cpp、MLX
- OpenAI 与 Anthropic 兼容 API，支持流式与工具调用
- Web UI、CLI、Python SDK 三种部署管理方式，支持分布式 serving

## 适用场景

- 在自己的服务器或集群上自托管并运行各类开源模型
- 为应用提供 OpenAI 兼容的模型 API 端点
- 在 Web UI 中对已部署模型做吞吐与延迟基准测试
- 在异构硬件（CPU/GPU/Apple Silicon/MLU）上统一管理模型部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Xinference (Xorbits Inference) is an open-source distributed inference platform.**
> L5: Deploy and run models on heterogeneous hardware, from a local machine to a distributed cluster. Xinference includes 
> L66: |Engines and hardware|Choose vLLM, SGLang, TRT-LLM, Transformers, llama.cpp, or MLX for supported LLMs. Hardware su
> L68: |APIs and tools|OpenAI- and Anthropic-compatible endpoints, with streaming and tool calling where supported. Deploy

## 星数曲线

```mermaid
xychart-beta
    title "xorbitsai/inference 星数(近 23 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 9619 --> 9692
    line [9633, 9635, 9636, 9625, 9646, 9651, 9653, 9655, 9658, 9661, 9663, 9666, 9667, 9666, 9667, 9668, 9667, 9670, 9674, 9676, 9680, 9684, 9686]
```

2026-10-30 9,633 → 2026-12-02 9,686（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `6b969b9988f9` · [字段定义](../../DATASET.md)*
