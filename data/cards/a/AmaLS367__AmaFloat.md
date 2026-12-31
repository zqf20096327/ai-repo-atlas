# AmaLS367/AmaFloat

⭐ 207 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/AmaLS367/AmaFloat) · 个人维护

**LLM BF16 权重无损压缩编解码器与多后端推理运行时**

用 Rust 编写的 BF16 大模型与扩散模型无损压缩及推理运行时：按指数实际所需位数编码权重并以 Huffman 存于显存、GEMV 内核内即时解码，压缩至原大小约 67%，SHA-256 回环一致，无需校准数据。支持 CUDA（sm_75+）、Vulkan、Metal、CPU 与 PyTorch/ComfyUI 后端，提供投机解码、无损 KV 缓存与 MoE 专家缓存，并以 amafloat serve 提供 OpenAI/Ollama/Anthropic 兼容 API。PyPI wheel 内置 Vulkan 引擎，CUDA 路径需源码构建。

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

- BF16 权重无损压缩至约 66.9–67.7%，SHA-256 位级一致回环
- CUDA megakernel（sm_75+）、Vulkan 1.2、Metal 3、CPU 多后端
- 投机解码（--spec/--mtp）、无损 KV 缓存（--kvz）、MoE 专家缓存
- amafloat serve 提供 OpenAI/Ollama/Anthropic 兼容 API 服务

## 适用场景

- 在 4–16 GB 显存显卡上以全精度运行原本装不下的模型
- 为已有 OpenAI 客户端提供本地推理 API 服务
- 将 .safetensors 权重压缩为 .amaf 以节省磁盘与显存
- 在 diffusers/ComfyUI 中对扩散模型做无损显存节省

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L54: **AmaFloat** is a lossless compression codec and multi-backend inference runtime for BF16 LLMs and diffusion models
> L65: - 🌐 **One-line install & broad ecosystem.** `pip install amafloat` (Vulkan on Windows & Linux), portable CUDA megak
> L99: |**CUDA** (`sm_75+`)|✅ Supported|Persistent megakernel (`amafloat-run` / `amafloat-serve`), speculative decoding (`

## 星数曲线

```mermaid
xychart-beta
    title "AmaLS367/AmaFloat 星数(近 19 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 226
    line [17, 20, 22, 28, 34, 35, 40, 41, 46, 48, 58, 62, 63, 65, 72, 73, 77, 100, 207]
```

2026-12-10 17 → 2026-12-31 207（+190）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7d05232e47a7` · [字段定义](../../DATASET.md)*
