# AmaLS367/AmaFloat

⭐ 62 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/AmaLS367/AmaFloat) · 个人维护

**LLM 无损 BF16 权重压缩编解码器与多后端 Rust 推理运行时**

纯 Rust 编写的 BF16 大模型无损压缩方案与推理运行时：按指数实际所需位宽编码权重并 Huffman 存于显存，在 GEMV kernel 内寄存器中即时解码，声称 SHA-256 逐位一致、压缩到约 67%、无需校准数据。支持 CUDA（sm_75+ 持久 megakernel、投机解码）、Vulkan 1.2、Metal 3 与 CPU 后端，提供终端聊天、兼容 OpenAI/Ollama/Anthropic 协议的 API server、diffusers/ComfyUI 集成及 mistral.rs 的 --isq amaf 接入。默认 pip 安装无需 CUDA toolkit；Metal 后端标注未在硬件上实测。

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

- BF16 权重无损压缩至约 67%，SHA-256 逐位一致回读验证
- CUDA megakernel 支持投机解码（--spec/--mtp）与无损 KV cache（--kvz）
- pip 安装自带 Vulkan 引擎，覆盖 AMD/Intel/NVIDIA GPU；另支持 Metal 与 CPU 后端
- serve 命令提供 OpenAI / Ollama / Anthropic 兼容 API

## 适用场景

- 在 4–16 GB 显存的 GPU 上运行原本放不下的 8–9B 模型
- 压缩 .safetensors 权重以减少磁盘与显存占用且不改变输出
- 为本地模型启动兼容 OpenAI 协议的 API 服务
- 在 ComfyUI/diffusers 中做扩散模型的显存压缩

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L38: **AmaFloat** is a lossless compression codec and multi-backend inference runtime for BF16 LLMs and diffusion models
> L49: - 🌐 **One-line install & broad ecosystem.** `pip install amafloat` (Vulkan on Windows & Linux), portable CUDA megak
> L81: |**CUDA** (`sm_75+`)|✅ Supported|Persistent megakernel (`amafloat-run` / `amafloat-serve`), speculative decoding (`

## 星数曲线

```mermaid
xychart-beta
    title "AmaLS367/AmaFloat 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 13 --> 66
    line [17, 20, 22, 28, 34, 35, 40, 41, 46, 48, 58, 62]
```

2026-12-10 17 → 2026-12-23 62（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6604556fa6c9` · [字段定义](../../DATASET.md)*
