# vllm-project/llm-compressor

⭐ 4,028 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/vllm-project/llm-compressor) · [官网](https://docs.vllm.ai/projects/llm-compressor) · 组织维护 · 中文 README

**面向 vLLM 部署的 LLM 压缩量化库**

llmcompressor 是为 vLLM 部署场景构建的模型优化库，提供权重、激活、KV Cache 与注意力量化算法（GPTQ/AWQ/SmoothQuant/AutoRound/SpinQuant/REAP 剪枝等），兼容 Hugging Face 模型与仓库，以 compressed-tensors 格式保存检查点。支持 DDP 与磁盘卸载以压缩大模型，通过 oneshot API 调用。由 Red Hat AI 与 vLLM Project 维护，PyPI 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持权重/激活/KV Cache/注意力多类量化与 W8A8、NVFP4、MXFP4 等精度格式
- 集成 GPTQ、AWQ、SmoothQuant、AutoRound、SpinQuant、REAP 专家剪枝等算法
- 以 compressed-tensors 格式保存，可在 vLLM 中加载运行
- 支持 DDP 分布式与磁盘卸载压缩大模型

## 适用场景

- 为 vLLM 部署准备量化后的模型检查点
- 将超大模型压到单卡可部署的精度（如 FP4/INT4）
- 对 MoE、多模态模型做架构定制量化

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L19: `llmcompressor` is the fast, efficient, and easy-to-use library for optimizing models for deployment with vLLM, inc
> L21: * Comprehensive set of quantization algorithms and transforms for weight, activation, KV cache, and attention quant
> L23: * Models saved in the `compressed-tensors` format, compatible with vLLM

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/llm-compressor 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 3967 --> 4033
    line [3972, 3976, 3978, 3980, 3981, 3986, 3987, 3993, 3995, 3998, 3999, 4002, 4005, 4008, 4009, 4011, 4014, 4019, 4021, 4023, 4024, 4026, 4028]
```

2026-11-18 3,972 → 2026-12-17 4,028（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9fb0fdb93191` · [字段定义](../../DATASET.md)*
