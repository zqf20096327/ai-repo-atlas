# vllm-project/vllm-torchtpu

⭐ 152 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/vllm-project/vllm-torchtpu) · [官网](https://vllm-torchtpu.readthedocs.io/) · 组织维护

**vLLM 的 PyTorch 原生 TPU 后端插件：在 TPU 上运行 vLLM**

以 vllm-torchtpu 包发布的 vLLM 平台插件，通过 TorchTPU 与自定义 Pallas 内核（注意力、MoE、量化矩阵乘）在 Google Cloud TPU 上运行 vLLM 标准模型，无需修改模型代码；保留原 CLI 与 OpenAI 兼容服务器。支持 TP/DP/PP/EP 多种并行、投机解码、前缀缓存、多 LoRA 与多模态。面向需在 TPU 硬件上部署大模型推理服务的运维与开发者。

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

- PyTorch 模型无需重写即可在 TPU 上运行
- Pallas 内核：Ragged Paged Attention、稀疏/稠密 MLA、融合 MoE、FP8/INT8/MXFP4 量化
- 单机/多机 TPU slice 的并行扩展与 P/D 分离服务
- 复用标准 vLLM 功能与 OpenAI 兼容接口

## 适用场景

- 在 Cloud TPU 上部署 OpenAI 兼容的模型推理服务
- 多主机 TPU 集群上的大规模并行推理
- 为现有 vLLM 部署迁移到 TPU 硬件

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: **vLLM TorchTPU** is the PyTorch-native TPU backend for vLLM. It is an out-of-tree vLLM platform plugin, packaged as
> L11: The goal is simple: **the same vLLM you already use — same CLI, same OpenAI-compatible server, same model definitio
> L21: ## Supported hardware

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-torchtpu 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 108 --> 156
    line [123, 112, 131, 133, 134, 136, 137, 138, 140, 142, 145, 146, 147, 148, 151, 152, 152]
```

2026-11-02 123 → 2026-12-05 152（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1ed8d45c91b8` · [字段定义](../../DATASET.md)*
