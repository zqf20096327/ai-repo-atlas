# AmaLS367/AmaFloat

⭐ 72 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/AmaLS367/AmaFloat) · 个人维护

**BF16 LLM 无损权重压缩与多后端推理运行时**

以纯 Rust/CUDA/Vulkan/Metal 实现的 BF16 无损压缩编解码器与多后端推理运行时：按指数实际位数压缩权重至约 67%，Huffman 编码驻留显存并在 GEMV 内核中即时解码，SHA-256 位级一致、无校准数据、无量化误差。支持 CUDA（sm_75+）、Vulkan 1.2、Metal（未实测）、CPU 后端，含投机解码、无损 KV 缓存与 MoE 专家缓存；提供 pip 安装的 CLI 聊天、OpenAI/Ollama/Anthropic 兼容 API 服务器及 mistral.rs 集成。Metal 后端声明未在硬件上运行。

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

- BF16 权重无损压缩至 67.0–67.7%，SHA-256 位级一致往返
- CUDA/Vulkan/Metal/CPU 多后端推理，pip wheel 免编译免 CUDA toolkit
- 投机解码（--spec/--mtp）、无损 KV 缓存（--kvz）、MoE 专家缓存（--expert-cache）
- amafloat serve 提供 OpenAI/Ollama/Anthropic 兼容 API

## 适用场景

- 在 4–16 GB 显存 GPU 上以全精度运行原本放不下的 BF16 模型
- 为本地模型启动 OpenAI/Ollama/Anthropic 兼容 API 服务器
- 对 .safetensors 权重做可校验的无损磁盘压缩
- 在 ComfyUI/diffusers 中做位级一致的扩散模型推理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L40: **AmaFloat** is a lossless compression codec and multi-backend inference runtime for BF16 LLMs and diffusion models
> L51: - 🌐 **One-line install & broad ecosystem.** `pip install amafloat` (Vulkan on Windows & Linux), portable CUDA megak
> L86: |**Vulkan** (`1.2`)|✅ Supported|Powers `pip install amafloat` & standalone ZIPs (`--backend vulkan` on AMD, Intel, 

## 星数曲线

```mermaid
xychart-beta
    title "AmaLS367/AmaFloat 星数(近 15 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 12 --> 77
    line [17, 20, 22, 28, 34, 35, 40, 41, 46, 48, 58, 62, 63, 65, 72]
```

2026-12-10 17 → 2026-12-26 72（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4626ec4fdbb8` · [字段定义](../../DATASET.md)*
