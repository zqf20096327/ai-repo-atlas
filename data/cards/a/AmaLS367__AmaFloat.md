# AmaLS367/AmaFloat

⭐ 48 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/AmaLS367/AmaFloat) · 个人维护

**LLM 无损 BF16 权重压缩与多后端推理运行时**

用 Rust 编写的 BF16 无损压缩编码器与多后端推理运行时：按指数实际所需位数编码权重，Huffman 编码保留在 VRAM 中、在 GEMV kernel 寄存器内即时解码，压缩至 BF16 尺寸的约 67%，SHA-256 位级一致回转，无需校准数据。支持 CUDA（sm_75+）、Vulkan 1.2、Metal 3 与 CPU 后端，提供投机解码、无损 KV 压缩与 MoE 专家缓存，可经 pip 安装并通过 OpenAI/Ollama/Anthropic 兼容 API 提供服务，也可作为 mistral.rs 的 ISQ 编码器使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无损 BF16 权重压缩（.safetensors → .amaf），SHA-256 位级一致回转，零困惑度损失、无需校准数据
- CUDA/Vulkan/Metal/CPU 多后端推理运行时，权重在 VRAM 内 Huffman 编码、kernel 内即时解码
- 投机解码（--spec/--mtp）、无损 KV 缓存（--kvz）、MoE 专家缓存（--expert-cache）
- OpenAI/Ollama/Anthropic 兼容 API 服务器，及 mistral.rs --isq amaf 集成

## 适用场景

- 在 4-16 GB 显存的 GPU 上运行原本放不下的 BF16 模型
- 通过本地 API 服务器接入 OpenAI/Ollama/Anthropic 兼容客户端
- 在磁盘与显存中无损压缩模型权重
- 在 mistral.rs 或 ComfyUI/diffusers 流程中使用压缩权重

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L38: **AmaFloat** is a lossless compression codec and multi-backend inference runtime for BF16 LLMs and diffusion models
> L49: - 🌐 **One-line install & broad ecosystem.** `pip install amafloat` (Vulkan on Windows & Linux), portable CUDA megak
> L81: |**CUDA** (`sm_75+`)|✅ Supported|Persistent megakernel (`amafloat-run` / `amafloat-serve`), speculative decoding (`

## 星数曲线

```mermaid
xychart-beta
    title "AmaLS367/AmaFloat 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 14 --> 51
    line [17, 20, 22, 28, 34, 35, 40, 41, 46, 48]
```

2026-12-10 17 → 2026-12-21 48（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fab48a4acc49` · [字段定义](../../DATASET.md)*
