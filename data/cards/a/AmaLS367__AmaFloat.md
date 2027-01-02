# AmaLS367/AmaFloat

⭐ 230 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/AmaLS367/AmaFloat) · 个人维护

**给 BF16 LLM 权重做无损压缩并提供多后端推理运行时**

用纯 Rust 实现的无损 BF16 权重压缩编码器与多后端推理运行时：按指数实际位数重新编码权重并在 VRAM 内 Huffman 存储、GEMV 内核寄存器中即时解码，输出与 BF16 权重逐位一致（SHA-256 校验），体积降至约 67%，无需校准数据。支持 CUDA（sm_75+）、Vulkan 1.2、Metal 3、CPU 后端，提供投机解码、无损 KV 缓存、MoE 专家缓存；可作为 OpenAI/Ollama/Anthropic 兼容 API 服务器运行，并集成进 mistral.rs、diffusers/ComfyUI。pip 安装路径无需 Rust 编译器或 CUDA toolkit。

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

- BF16 权重无损压缩至 66.9–67.7%，SHA-256 逐位一致回环验证
- CUDA/Vulkan/Metal/CPU 多后端推理，支持投机解码与无损 KV 缓存
- 提供 OpenAI/Ollama/Anthropic 兼容的 API 服务器（amafloat serve）
- 通过 amafloat-torch 与 ComfyUI 节点支持 diffusers 扩散模型的位一致推理

## 适用场景

- 在 4–16 GB 显存的 GPU 上运行原本装不下的 BF16 模型
- 本地起一个 OpenAI 兼容的推理服务器给现有客户端调用
- 压缩 .safetensors 模型文件以节省磁盘与显存

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L55: **AmaFloat** is a lossless compression codec and multi-backend inference runtime for BF16 LLMs and diffusion models
> L67: - 🌐 **One-line install & broad ecosystem.** `pip install amafloat` (Vulkan on Windows & Linux), portable CUDA megak
> L101: |**CUDA** (`sm_75+`)|✅ Supported|Persistent megakernel (`amafloat-run` / `amafloat-serve`), speculative decoding (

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e2b242e1f3a3` · [字段定义](../../DATASET.md)*
