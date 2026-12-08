# xorbitsai/inference

⭐ 9,707 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/xorbitsai/inference) · [官网](https://inference.readthedocs.io) · 组织维护 · 中文 README

**分布式模型推理平台：本地到集群部署多模态模型并提供 OpenAI 兼容 API**

Xinference 是开源分布式推理平台，内置 400+ 模型覆盖语言、视觉、嵌入、重排、图像、音频、视频及实验性的决策、3D 与世界生成模型，支持注册自定义模型（含 Flexible 类型的传统 ML 模型）。可选用 vLLM、SGLang、TRT-LLM、Transformers、llama.cpp、MLX 等引擎，在 CPU、GPU、Apple Silicon 及 MLU 上运行，支持单机到多 worker 分布式部署与 prefill/decode 分离。通过 Web UI、CLI、Python SDK 管理模型，以 OpenAI/Anthropic 兼容端点对外服务。另提供含高可用、权限治理、可观测性的 Xinference Enterprise 商业版。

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

- 400+ 内置模型目录，支持注册自定义与 Flexible 传统 ML 模型
- 多引擎可选：vLLM、SGLang、TRT-LLM、Transformers、llama.cpp、MLX
- OpenAI/Anthropic 兼容端点，含流式与工具调用
- Web UI 内置模型性能基准测试（吞吐、TTFT、TPOT）

## 适用场景

- 在笔记本或分布式集群上部署并服务多种模态模型
- 为应用提供 OpenAI 兼容 API 接入点
- 用 Web UI 管理模型部署并做并发性能对比
- 在异构硬件（CPU/GPU/Apple Silicon/MLU）上运行推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Xinference (Xorbits Inference) is an open-source distributed inference platform.**
> L5: Deploy and run models on heterogeneous hardware, from a local machine to a distributed cluster. Xinference includes 
> L67: |Engines and hardware|Choose vLLM, SGLang, TRT-LLM, Transformers, llama.cpp, or MLX for supported LLMs. Hardware su

## 星数曲线

```mermaid
xychart-beta
    title "xorbitsai/inference 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 9640 --> 9713
    line [9646, 9651, 9653, 9655, 9658, 9661, 9663, 9666, 9667, 9666, 9667, 9668, 9667, 9670, 9674, 9676, 9680, 9684, 9686, 9694, 9698, 9704, 9707, 9707]
```

2026-11-08 9,646 → 2026-12-08 9,707（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6e6668344242` · [字段定义](../../DATASET.md)*
