# MuhammadSadiyev/zllm

⭐ 43 · C · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/MuhammadSadiyev/zllm) · [官网](https://huggingface.co/xabarquti) · 个人维护

**本地 LLM 推理引擎：SSD 文档记忆加速本地问答**

用 C 编写的本地 LLM 推理引擎，目标是在笔记本、服务器和 GPU 上以较少配置运行本地模型。核心机制包括：将压缩后的文档记忆直接存于 NVMe SSD 以加速长文档问答、提供兼容 OpenAI API 的 `zllm serve` 服务、独立的 C11 推理引擎 `zllm-run` 与单文件 `.zllm` 模型格式（内嵌 BPE tokenizer、FP16 KV cache、SSD KV 页读写）。可选 llama-cpp 后端运行本地 GGUF 模型，需 CUDA 时走动态 Driver API/NVRTC。首次运行自动下载 Qwen2.5-1.5B-Instruct。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 压缩文档记忆存于 SSD，长文档问答无需重读原文
- 提供兼容 OpenAI API 的服务端 `zllm serve`
- 零依赖 C11 推理引擎与单文件 `.zllm` 模型格式
- 可选 `--backend llama-cpp` 加载本地 GGUF 模型（含 CUDA）

## 适用场景

- 在笔记本 CPU/GPU 上本地运行小模型做推理
- 对本地文档建立索引后进行问答（RAG）
- 用 `zllm serve` 提供 OpenAI 兼容的本地 API

## 场景标签

`推理引擎` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L17: It saves compressed document memory directly on your SSD (answering questions over long files **15x to 21x faster**
> L37: For maximum CPU or CUDA GPU speed (`18.4x` CPU / `15.5x` GPU speedup), pass any local GGUF model with `--backend ll

## 星数曲线

```mermaid
xychart-beta
    title "MuhammadSadiyev/zllm 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 30 --> 44
    line [31, 43, 43]
```

2026-12-28 31 → 2026-12-31 43（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e6356334cf1c` · [字段定义](../../DATASET.md)*
