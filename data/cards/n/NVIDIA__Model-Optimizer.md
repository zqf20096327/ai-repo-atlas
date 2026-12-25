# NVIDIA/Model-Optimizer

⭐ 5,862 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/NVIDIA/Model-Optimizer) · [官网](https://nvidia.github.io/Model-Optimizer/) · 组织维护

**模型压缩与量化库：为部署框架导出优化后的模型**

NVIDIA 提供的 Python 库，包含量化、剪枝、蒸馏、神经架构搜索、投机解码、稀疏化等模型优化技术。输入 Hugging Face、PyTorch 或 ONNX 模型，通过 Python API 组合优化技术并导出量化后的 checkpoint，可直接部署到 TensorRT-LLM、TensorRT、vLLM、SGLang 等推理框架。与 Megatron-Bridge、Megatron-LM、Hugging Face Accelerate 集成以支持需要训练的优化技术，另提供预量化 checkpoint 下载。当前仍处于 pre-1.0（0.x）阶段，弃用特性约有 1 个版本的迁移期。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 量化（PTQ/QAT）、剪枝、蒸馏、NAS、投机解码、稀疏化技术通过 Python API 组合
- 支持 Hugging Face、PyTorch、ONNX 模型输入，统一 HF 导出 API 覆盖 transformers 与 diffusers
- 量化 checkpoint 可导出部署到 TensorRT-LLM、TensorRT、vLLM、SGLang
- 提供 Claude Code 与 Codex 的 agent skills 插件安装方式

## 适用场景

- 将 LLM/VLM 量化为 FP8/NVFP4 后部署到 vLLM 或 TensorRT-LLM 加速推理
- 用剪枝加蒸馏压缩大模型以降低显存占用
- 训练投机解码的 draft 模块降低推理延迟
- 科研中使用 PTQ/QAT 并引用其 BibTeX

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L13: **NVIDIA Model Optimizer** (referred to as **Model Optimizer**, or **ModelOpt**) is a library comprising state-of-t
> L20: **[Export for deployment]** Seamlessly integrated within the NVIDIA AI software ecosystem, the quantized checkpoint
> L17: **[Optimize]** Model Optimizer provides Python APIs for users to easily compose the above model optimization techni

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/Model-Optimizer 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 5648 --> 5881
    line [5667, 5679, 5684, 5685, 5690, 5701, 5709, 5718, 5726, 5731, 5737, 5750, 5763, 5772, 5777, 5780, 5787, 5793, 5804, 5818, 5831, 5835, 5842, 5852, 5859, 5858, 5862]
```

2026-11-26 5,667 → 2026-12-25 5,862（+195）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2f2c14ae7ed3` · [字段定义](../../DATASET.md)*
