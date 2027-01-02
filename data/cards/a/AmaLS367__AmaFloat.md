# AmaLS367/AmaFloat

⭐ 303 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/AmaLS367/AmaFloat) · 个人维护

**BF16 大模型无损压缩与多后端 CUDA/Vulkan/Metal 推理运行时**

纯 Rust 编写的 BF16 LLM 与扩散模型无损压缩编解码器及多后端推理运行时。机制：按指数实际所需位存储权重并在 VRAM 内保持 Huffman 编码，GEMV 内核寄存器中即时解码，无需校准数据，SHA-256 位级一致往返，权重体积约 67%。后端覆盖 CUDA（sm_75+）、Vulkan 1.2、Metal 3、OpenGL 与 CPU，另集成 mistral.rs（--isq amaf）、diffusers/ComfyUI 的 PyTorch 包，并提供 OpenAI/Ollama/Anthropic 兼容 API 服务器。PyPI wheel 免编译；CUDA megakernel 需 cargo 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BF16 无损压缩至 66.9–67.7%，SHA-256 位级一致，无校准数据
- 多后端推理：CUDA megakernel、Vulkan 1.2、Metal 3、OpenGL、CPU
- 投机解码、无损 KV cache、MoE 专家缓存等加速选项
- 兼容 OpenAI/Ollama/Anthropic API 的本地 serve 服务器

## 适用场景

- 在 4 GB 显存的笔记本上无损运行原本放不下的 LLM
- 为本地模型提供 OpenAI 兼容 API 服务
- 压缩 .safetensors 权重文件节省磁盘与显存
- 在 ComfyUI/diffusers 中无损运行扩散模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L55: **AmaFloat** is a lossless compression codec and multi-backend inference runtime for BF16 LLMs and diffusion models
> L67: - 🌐 **One-line install & broad ecosystem.** `pip install amafloat` (Vulkan on Windows & Linux), portable CUDA megak
> L103: |**CUDA** (`sm_75+`)|✅ Supported|Persistent megakernel (`amafloat-run` / `amafloat-serve`), speculative decoding (

## 星数曲线

```mermaid
xychart-beta
    title "AmaLS367/AmaFloat 星数(近 21 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 251
    line [17, 20, 22, 28, 34, 35, 40, 41, 46, 48, 58, 62, 63, 65, 72, 73, 77, 100, 207, 230, 230]
```

2026-12-10 17 → 2027-01-02 230（+213）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c4aa15339fff` · [字段定义](../../DATASET.md)*
