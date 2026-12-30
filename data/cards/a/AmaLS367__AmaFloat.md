# AmaLS367/AmaFloat

⭐ 100 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/AmaLS367/AmaFloat) · 个人维护

**BF16 大模型无损压缩与 CUDA/Vulkan/Metal 推理运行时**

纯 Rust 编写的 BF16 无损压缩编解码器与多后端推理运行时：按指数实际所需位数编码权重并以 Huffman 存于显存，在 GEMV 内核寄存器中即时解码，输出与 BF16 位一致（SHA-256 校验），权重体积约为原 67%，无需校准数据。支持 CUDA（sm_75+）、Vulkan 1.2、Metal 3 与 CPU 后端，提供投机解码、无损 KV cache、MoE 专家缓存，并以 OpenAI/Ollama/Anthropic 兼容 API server 形式提供；集成 mistral.rs 与 diffusers/ComfyUI。PyPI wheel 免 Rust 编译与 CUDA toolkit。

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

- BF16 权重无损压缩至 66.9–67.7%，SHA-256 位一致往返
- 多后端推理：CUDA megakernel、Vulkan（AMD/Intel/NVIDIA）、Metal 3、CPU
- OpenAI / Ollama / Anthropic 兼容 API server（amafloat serve）
- 投机解码、无损 KV cache、MoE 专家缓存加速

## 适用场景

- 在 4 GB 显存笔记本上运行原本放不下的 8B–9B 模型
- 为已有 OpenAI 客户端提供本地推理服务
- 把 .safetensors 权重压成 .amaf 减少磁盘与显存占用
- 在 diffusers/ComfyUI 中对扩散模型做位一致省显存推理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L41: **AmaFloat** is a lossless compression codec and multi-backend inference runtime for BF16 LLMs and diffusion models
> L52: - 🌐 **One-line install & broad ecosystem.** `pip install amafloat` (Vulkan on Windows & Linux), portable CUDA megak

## 星数曲线

```mermaid
xychart-beta
    title "AmaLS367/AmaFloat 星数(近 18 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 9 --> 108
    line [17, 20, 22, 28, 34, 35, 40, 41, 46, 48, 58, 62, 63, 65, 72, 73, 77, 100]
```

2026-12-10 17 → 2026-12-30 100（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8419797d75df` · [字段定义](../../DATASET.md)*
