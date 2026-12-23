# vllm-project/vllm-torchtpu

⭐ 163 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/vllm-project/vllm-torchtpu) · [官网](https://vllm-torchtpu.readthedocs.io/) · 组织维护

**vLLM 的 PyTorch 原生 TPU 后端插件，不改模型代码在 Google TPU 上运行推理**

vLLM 的 out-of-tree 平台插件（vllm-torchtpu），通过 TorchTPU（torch.compile backend=tpu）与 Pallas 自定义内核（注意力、MoE、量化矩阵乘），把 vLLM 标准的 PyTorch 模型定义运行在 Google Cloud TPU 上。保持与 vLLM 相同的 CLI、OpenAI 兼容服务器与模型定义，支持 TP/DP/PP/EP 多维并行、前缀缓存、投机解码、结构化输出与多模态输入。需 Python 3.12 与 Cloud TPU VM，支持 TPU v7x/v6e/v5e 等代次；纯 JAX 模型部署路径由独立的 vLLM JAX 承担。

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

- 以 vLLM 平台插件形式运行标准 PyTorch 模型定义，无需改模型代码
- Pallas 内核：Ragged Paged Attention、fused MoE、FP8/INT8/MXFP4 量化矩阵乘
- TP/DP/PP/EP 并行与 prefill/decode 分离服务，支持单机与多机 TPU slice
- 沿用 vLLM 标准功能：投机解码、前缀缓存、多 LoRA、结构化输出、多模态

## 适用场景

- 在 Cloud TPU 上以 vLLM 部署并服务 PyTorch 模型
- 利用多主机 TPU slice 做大规模并行推理与 P/D 分离部署
- 在 TPU 上运行 FP8/INT8/MXFP4 量化模型
- 通过 Kubernetes 部署 TPU 推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: **vLLM TorchTPU** is the PyTorch-native TPU backend for vLLM. It is an out-of-tree vLLM platform plugin, packaged as
> L11: The goal is simple: **the same vLLM you already use — same CLI, same OpenAI-compatible server, same model definitio
> L35: `vllm-torchtpu` requires **Python 3.12** on a Cloud TPU VM. Install `vllm-torchtpu` from PyPI and a matching vLLM w

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-torchtpu 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 145 --> 164
    line [146, 147, 148, 151, 152, 153, 155, 156, 158, 159, 161, 163, 163]
```

2026-11-24 146 → 2026-12-23 163（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d3a9e668648c` · [字段定义](../../DATASET.md)*
