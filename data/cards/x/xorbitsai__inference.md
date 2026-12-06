# xorbitsai/inference

⭐ 9,704 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/xorbitsai/inference) · [官网](https://inference.readthedocs.io) · 组织维护 · 中文 README

**开源分布式推理平台：一键部署并服务多模态模型**

Xinference (Xorbits Inference) 是一个开源分布式推理平台，内置 400+ 模型，覆盖语言、视觉、嵌入、重排、图像、音频、视频及实验性的决策、3D 与世界生成模型，支持注册自定义模型。部署从单机到分布式集群，可选择 vLLM、SGLang、TRT-LLM、Transformers、llama.cpp、MLX 等引擎，硬件覆盖 CPU、GPU、Apple Silicon 与 MLU。通过 Web UI、CLI、Python SDK 管理部署，并以 OpenAI 兼容 API 对外提供服务，另有含高可用与权限治理的 Enterprise 商业版。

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

- 400+ 内置模型，支持语言/视觉/嵌入/重排/图像/音频/视频等类型
- 多引擎可选：vLLM、SGLang、TRT-LLM、Transformers、llama.cpp、MLX
- 分布式部署支持跨 worker 运行大模型与 prefill/decode 分离
- OpenAI 与 Anthropic 兼容端点，附 Web UI、CLI、Python SDK

## 适用场景

- 在本地笔记本或 GPU 服务器上自托管 LLM 并通过 OpenAI 兼容 API 调用
- 在集群中部署和管理多副本、多引擎的模型服务
- 在 Web UI 中对已部署的聊天模型做吞吐与延迟基准测试
- 为 LangChain、LlamaIndex、Dify 等应用接入模型后端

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
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 9618 --> 9711
    line [9625, 9646, 9651, 9653, 9655, 9658, 9661, 9663, 9666, 9667, 9666, 9667, 9668, 9667, 9670, 9674, 9676, 9680, 9684, 9686, 9694, 9698, 9704, 9704]
```

2026-11-06 9,625 → 2026-12-06 9,704（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ac665491ce21` · [字段定义](../../DATASET.md)*
