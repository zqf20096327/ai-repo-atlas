# AmaLS367/AmaFloat

⭐ 65 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/AmaLS367/AmaFloat) · 个人维护

**LLM 的无损 BF16 权重压缩编解码器与多后端推理运行时**

纯 Rust 编写的 BF16 大模型与扩散模型无损压缩格式（.amaf）及推理运行时：按指数实际位数分配比特并用 Huffman 编码权重，压缩至原 BF16 大小约 67%，SHA-256 逐位一致回读，无校准数据、无量化误差。运行时支持 CUDA（sm_75+）、Vulkan 1.2、Metal 与 CPU 后端，提供终端聊天 CLI、OpenAI/Ollama/Anthropic 兼容 API 服务器、投机解码与无损 KV 压缩，并以 PyPI 包分发；CUDA 路径需从源码用 cargo 构建。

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

- .amaf 无损压缩至 BF16 的 67.0–67.7%，SHA-256 位一致往返
- 多后端运行时：CUDA megakernel、Vulkan、Metal、CPU（经 mistral.rs / candle）
- 投机解码（--spec/--mtp）、无损 KV cache（--kvz）与 MoE 专家缓存
- amafloat serve 提供 OpenAI / Ollama / Anthropic 兼容 API

## 适用场景

- 在 4–8 GB 显存 GPU 上以无损方式运行原本放不下的模型
- 为本地推理服务提供 OpenAI/Ollama 兼容 API 端点
- 对 .safetensors 权重做磁盘体积压缩并逐位校验
- 在 diffusers / ComfyUI 中降低扩散模型显存占用

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L39: **AmaFloat** is a lossless compression codec and multi-backend inference runtime for BF16 LLMs and diffusion models
> L50: - 🌐 **One-line install & broad ecosystem.** `pip install amafloat` (Vulkan on Windows & Linux), portable CUDA megak
> L54: Install AmaFloat from PyPI and start a terminal chat. The PyPI wheels bundle the **Vulkan** engine for **Windows x6

## 星数曲线

```mermaid
xychart-beta
    title "AmaLS367/AmaFloat 星数(近 14 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 13 --> 69
    line [17, 20, 22, 28, 34, 35, 40, 41, 46, 48, 58, 62, 63, 65]
```

2026-12-10 17 → 2026-12-25 65（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `141d78fee48a` · [字段定义](../../DATASET.md)*
