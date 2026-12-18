# vllm-project/llm-compressor

⭐ 4,034 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/vllm-project/llm-compressor) · [官网](https://docs.vllm.ai/projects/llm-compressor) · 组织维护 · 中文 README

**面向 vLLM 部署的 LLM 压缩量化库**

llmcompressor 由 Red Hat AI 与 vLLM 项目维护，用于为 vLLM 部署优化模型：提供权重、激活、KV cache 与 attention 的量化及变换（GPTQ、AWQ、SmoothQuant、AutoRound、SpinQuant/QuIP、REAP 专家剪枝等），与 Hugging Face 模型和仓库集成，保存为 compressed-tensors 格式。支持 DDP 与磁盘 offloading 压缩超大模型。pip 安装；压缩后的 checkpoint 可在 vLLM 中加载运行，README 提供从量化到 vLLM 推理的示例流程。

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

- 支持 W8A8、FP8、NVFP4/MXFP4 等精度及 GPTQ/AWQ/SmoothQuant/AutoRound 等算法
- 输出 compressed-tensors 格式，可在 vLLM 中加载运行
- DDP 与磁盘 offloading 支持超大模型压缩
- 与 Hugging Face 模型和仓库集成

## 适用场景

- 压缩大模型 checkpoint 用于 vLLM 生产部署
- 对权重/激活/KV cache 做 FP8 或 FP4 量化
- 对超大 MoE 模型做专家剪枝与低比特量化

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L19: `llmcompressor` is the fast, efficient, and easy-to-use library for optimizing models for deployment with vLLM, inc
> L23: * Models saved in the `compressed-tensors` format, compatible with vLLM

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/llm-compressor 星数(近 23 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 3971 --> 4039
    line [3976, 3978, 3980, 3981, 3986, 3987, 3993, 3995, 3998, 3999, 4002, 4005, 4008, 4009, 4011, 4014, 4019, 4021, 4023, 4024, 4026, 4028, 4034]
```

2026-11-19 3,976 → 2026-12-18 4,034（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9709df581b3d` · [字段定义](../../DATASET.md)*
