# xorbitsai/inference

⭐ 9,764 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/xorbitsai/inference) · [官网](https://inference.readthedocs.io) · 组织维护 · 中文 README

**开源分布式模型推理平台：多引擎部署模型并经 OpenAI 兼容 API 提供服务**

Xorbitsai 开发的分布式推理平台，内置 400+ 语言、视觉、嵌入、重排序、图像、音频、视频、决策（实验性）、3D 生成（实验性）等类型模型，支持注册自定义模型（含 Flexible 类型传统 ML 模型）。可选 vLLM、SGLang、TRT-LLM、Transformers、llama.cpp、MLX 等引擎，在从笔记本到分布式集群的异构硬件上运行，支持单机多副本与跨 worker 大模型切分。通过 OpenAI/Anthropic 兼容端点、Python SDK 或 CLI 调用，Web UI 管理部署并内置性能测试。另设企业版提供高可用与安全治理（Apache 2.0 许可的开源版不含）。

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

- 内置 400+ 模型目录，覆盖语言/视觉/嵌入/重排序/音频/视频/3D 等类型
- 多引擎可选：vLLM、SGLang、TRT-LLM、Transformers、llama.cpp、MLX
- 单模型 ID 下并发服务不同引擎副本，支持跨 worker 分布式推理与 P/D 分离
- OpenAI 与 Anthropic 兼容端点，Web UI/CLI/Python SDK 三种管理方式

## 适用场景

- 在本地或集群上自托管部署大语言模型并通过 API 接入应用
- 一站式管理多模态（嵌入、重排序、语音、图像生成）模型服务
- 用 Web UI 对运行中模型做吞吐与延迟基准测试以选择服务配置

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Xinference (Xorbits Inference) is an open-source distributed inference platform.**
> L5: Deploy and run models on heterogeneous hardware, from a local machine to a distributed cluster. Xinference includes 
> L69: |APIs and tools|OpenAI- and Anthropic-compatible endpoints, with streaming and tool calling where supported. Deploy

## 星数曲线

```mermaid
xychart-beta
    title "xorbitsai/inference 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9692 --> 9771
    line [9698, 9704, 9707, 9712, 9716, 9718, 9719, 9720, 9723, 9725, 9727, 9730, 9733, 9737, 9744, 9747, 9749, 9750, 9752, 9753, 9757, 9759, 9765, 9765]
```

2026-12-04 9,698 → 2027-01-02 9,765（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b98faf1b00ea` · [字段定义](../../DATASET.md)*
