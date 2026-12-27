# AmaLS367/AmaFloat

⭐ 73 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/AmaLS367/AmaFloat) · 个人维护

**给开发者的 BF16 LLM 无损压缩与 CUDA 推理运行时**

纯 Rust 编写的无损压缩编解码器与多后端推理运行时：对 BF16 权重按指数所需位宽做 Huffman 编码，压缩到原尺寸约 67%，SHA-256 位一致回转，无需校准数据。支持 CUDA（sm_75+）、Vulkan 1.2、Metal 与 CPU 后端，提供投机解码、无损 KV 缓存、MoE 专家缓存等加速机制；通过 pip 安装后可运行终端聊天、启动 OpenAI/Ollama/Anthropic 兼容 API 服务器，并作为 `--isq amaf` 集成进 mistral.rs。Windows/Linux wheel 捆绑 Vulkan 引擎，无需 CUDA 工具链。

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

- .amaf 格式将 BF16 权重无损压缩到 67% 左右（SHA-256 位一致）
- CUDA/Vulkan/Metal/CPU 多后端，pip wheel 免编译免 CUDA 工具链
- 提供投机解码（--spec/--mtp）、无损 KV 缓存（--kvz）与 MoE 专家缓存
- amafloat serve 兼容 OpenAI / Ollama / Anthropic API，并集成 mistral.rs --isq amaf

## 适用场景

- 在显存不足以装下完整 BF16 模型的 GPU 上无损运行推理
- 为本地模型提供 OpenAI 兼容的 API 服务端点
- 减少模型权重磁盘占用并保持输出位一致
- 在 ComfyUI/diffusers 中减少扩散模型显存峰值

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L41: **AmaFloat** is a lossless compression codec and multi-backend inference runtime for BF16 LLMs and diffusion models
> L52: - 🌐 **One-line install & broad ecosystem.** `pip install amafloat` (Vulkan on Windows & Linux), portable CUDA megak
> L86: |**CUDA** (`sm_75+`)|✅ Supported|Persistent megakernel (`amafloat-run` / `amafloat-serve`), speculative decoding (`

## 星数曲线

```mermaid
xychart-beta
    title "AmaLS367/AmaFloat 星数(近 16 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 12 --> 78
    line [17, 20, 22, 28, 34, 35, 40, 41, 46, 48, 58, 62, 63, 65, 72, 73]
```

2026-12-10 17 → 2026-12-27 73（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2a1001411f0c` · [字段定义](../../DATASET.md)*
