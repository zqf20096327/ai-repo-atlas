# xorbitsai/inference

⭐ 9,749 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/xorbitsai/inference) · [官网](https://inference.readthedocs.io) · 组织维护

**分布式模型推理平台：从本地到集群部署并服务多模态模型**

Xinference 是开源分布式推理平台，内置 400+ 模型目录，覆盖语言、视觉、嵌入、重排序、图像、音频、视频、决策、3D 生成等类型，并支持注册自定义模型。用户可通过 Web UI、CLI 或 Python SDK 管理部署，引擎可选 vLLM、SGLang、TRT-LLM、Transformers、llama.cpp、MLX 等，经 OpenAI/Anthropic 兼容端点对外服务，支持单机到多 worker 的分布式运行与 P/D 分离。安装方式包括 pip、一键安装器、Docker 与 Kubernetes。另有企业版提供高可用与安全治理等能力。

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

- 内置 400+ 模型目录，支持注册自定义与传统 ML 模型（Flexible 类型）
- 多引擎可选：vLLM、SGLang、TRT-LLM、Transformers、llama.cpp、MLX、Strata
- OpenAI/Anthropic 兼容端点，支持流式与 tool calling
- Web UI 内置模型性能基准测试（吞吐、首 token 延迟等）

## 适用场景

- 在本地或分布式集群上自托管多种类型模型
- 通过 OpenAI 兼容 API 给应用接入模型
- 在 Web UI 中对运行中的模型做吞吐与延迟基准测试
- 将自有模型（含传统 ML）注册为可服务端点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Xinference (Xorbits Inference) is an open-source distributed inference platform.**
> L5: Deploy and run models on heterogeneous hardware, from a local machine to a distributed cluster. Xinference includes 
> L67: |Engines and hardware|Choose vLLM, SGLang, TRT-LLM, Transformers, llama.cpp, MLX, or Strata for supported LLMs. Har

## 星数曲线

```mermaid
xychart-beta
    title "xorbitsai/inference 星数(近 24 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9663 --> 9756
    line [9670, 9674, 9676, 9680, 9684, 9686, 9694, 9698, 9704, 9707, 9712, 9716, 9718, 9719, 9720, 9723, 9725, 9727, 9730, 9733, 9737, 9744, 9747, 9749]
```

2026-11-26 9,670 → 2026-12-25 9,749（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `173df2e0971d` · [字段定义](../../DATASET.md)*
