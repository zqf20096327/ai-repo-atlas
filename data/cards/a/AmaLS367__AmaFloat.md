# AmaLS367/AmaFloat

⭐ 230 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/AmaLS367/AmaFloat) · 个人维护 · 中文 README

**为 LLM 提供无损 BF16 权重压缩与多后端 CUDA/Vulkan/Metal 推理**

纯 Rust 编写的 BF16 无损压缩编解码器与多后端推理运行时：按指数实际位数对每个权重做熵编码（Huffman），权重以压缩态驻留显存、在 GEMV 内核寄存器中即时解码，输出与 BF16 位级一致（SHA-256 校验往返），权重体积约 67%，无需校准数据。支持 CUDA（sm_75+）、Vulkan 1.2、Metal 3、CPU 后端，提供投机解码、无损 KV 缓存、MoE 专家缓存，兼容 mistral.rs（--isq amaf）、diffusers/ComfyUI，并可启动 OpenAI/Ollama/Anthropic 兼容 API 服务器。面向在显存受限 GPU 上运行 LLM/扩散模型的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无损 BF16 压缩至约 66.9–67.7%，SHA-256 位级一致往返，零校准数据
- CUDA sm_75+ 持久 megakernel，支持 --spec/--mtp 投机解码与 --kvz 无损 KV 缓存
- pip 安装即用 Vulkan 后端（Windows/Linux），无需 Rust 编译器或 CUDA toolkit
- 提供 OpenAI/Ollama/Anthropic 兼容 API 服务器（amafloat serve）

## 适用场景

- 在 4 GB 显卡上无损运行原本放不下的 1.7B–2B 模型
- 16 GB 显卡上让 8B–9B 模型全部驻留显存避免溢出到内存
- 为已有 OpenAI 客户端提供本地推理 API 端点
- 在 ComfyUI/diffusers 工作流中压缩扩散模型权重

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L54: **AmaFloat** is a lossless compression codec and multi-backend inference runtime for BF16 LLMs and diffusion models
> L65: - 🌐 **One-line install & broad ecosystem.** `pip install amafloat` (Vulkan on Windows & Linux), portable CUDA megak
> L99: |**CUDA** (`sm_75+`)|✅ Supported|Persistent megakernel (`amafloat-run` / `amafloat-serve`), speculative decoding (`

## 星数曲线

```mermaid
xychart-beta
    title "AmaLS367/AmaFloat 星数(近 20 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 251
    line [17, 20, 22, 28, 34, 35, 40, 41, 46, 48, 58, 62, 63, 65, 72, 73, 77, 100, 207, 230]
```

2026-12-10 17 → 2027-01-01 230（+213）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `601254c143b9` · [字段定义](../../DATASET.md)*
