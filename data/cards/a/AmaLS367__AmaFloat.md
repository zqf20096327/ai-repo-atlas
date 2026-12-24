# AmaLS367/AmaFloat

⭐ 63 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/AmaLS367/AmaFloat) · 个人维护

**LLM 无损 BF16 权重压缩与多后端推理运行时**

纯 Rust 编写的无损压缩编解码器与多后端推理运行时，面向 BF16 LLM 与扩散模型：每个权重只按指数实际需要分配比特并以 Huffman 编码驻留 VRAM，在 GEMV 内核寄存器中即时解码，SHA-256 位级一致往返、无需校准数据。权重压缩至 BF16 的约 67%，支持 CUDA（sm_75+）、Vulkan 1.2、Metal 与 CPU 后端，提供 pip 轮子与 CLI 聊天、OpenAI/Ollama/Anthropic 兼容 API 服务器、投机解码与无损 KV cache。CUDA megakernel 需从源码用 cargo 构建；Metal 后端已实现但未经硬件实测。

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

- `.amaf` v3/v4 无损压缩 BF16 权重至 67%，SHA-256 位级一致往返，零校准数据
- 投机解码（--spec/--mtp）、无损 KV cache（--kvz）与 MoE 专家缓存（--expert-cache）
- 多后端：CUDA sm_75+ megakernel、Vulkan 1.2（pip 默认）、Metal 3、CPU
- amafloat serve 提供 OpenAI/Ollama/Anthropic 兼容 API，并集成 mistral.rs --isq amaf

## 适用场景

- 在 4 GB 显存笔记本上以位级一致方式运行原本装不下的 8–9B 模型
- 为本地模型启动 OpenAI/Ollama/Anthropic 兼容 API 服务
- 为 diffusers/ComfyUI 中的扩散模型节省显存
- 在 mistral.rs 中通过 --isq amaf 降低权重内存占用

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L38: **AmaFloat** is a lossless compression codec and multi-backend inference runtime for BF16 LLMs and diffusion models
> L49: - 🌐 **One-line install & broad ecosystem.** `pip install amafloat` (Vulkan on Windows & Linux), portable CUDA megak
> L53: Install AmaFloat from PyPI and start a terminal chat. The PyPI wheels bundle the **Vulkan** engine for **Windows x6

## 星数曲线

```mermaid
xychart-beta
    title "AmaLS367/AmaFloat 星数(近 13 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 13 --> 67
    line [17, 20, 22, 28, 34, 35, 40, 41, 46, 48, 58, 62, 63]
```

2026-12-10 17 → 2026-12-24 63（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `10f3abcb99b1` · [字段定义](../../DATASET.md)*
