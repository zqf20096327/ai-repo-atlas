# AmaLS367/AmaFloat

⭐ 41 · Cuda · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/AmaLS367/AmaFloat) · 个人维护

**LLM BF16 无损权重压缩库与多后端推理运行时**

纯 Rust 编写的 BF16 权重无损压缩编解码器与多后端推理运行时：按指数实际所需位宽编码权重，在 VRAM 中保持 Huffman 编码并在 GEMV kernel 内寄存器中即时解码，输出位级一致、无需校准数据。提供 pip 安装的 CLI（终端聊天）、OpenAI/Ollama/Anthropic 兼容 API 服务器（amafloat serve）、ComfyUI/diffusers 节点，以及 mistral.rs 的 --isq amaf 集成。CUDA 路径需从源码构建，pip 轮子捆绑 Vulkan 引擎。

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

- BF16 权重压缩至原大小 67% 左右，SHA-256 位级一致往返，无校准数据与困惑度损失
- CUDA（sm_75+）、Vulkan 1.2、Metal 3、CPU 多后端
- 投机解码（--spec/--mtp）、无损 KV cache（--kvz）与 MoE 专家缓存（--expert-cache）
- amafloat serve 提供 OpenAI / Ollama / Anthropic 兼容 API

## 适用场景

- 在显存有限的 GPU 上加载原本放不下的 BF16 模型
- 为本地模型启动 OpenAI/Ollama/Anthropic 兼容的 API 服务
- 在 ComfyUI/diffusers 工作流中对扩散模型做无损压缩以降低显存峰值

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L38: **AmaFloat** is a lossless compression codec and multi-backend inference runtime for BF16 LLMs and diffusion models
> L49: - 🌐 **One-line install & broad ecosystem.** `pip install amafloat` (Vulkan on Windows & Linux), portable CUDA megak
> L79: |Backend|Status|Notes|

## 星数曲线

```mermaid
xychart-beta
    title "AmaLS367/AmaFloat 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 15 --> 43
    line [17, 20, 22, 28, 34, 35, 40, 41]
```

2026-12-10 17 → 2026-12-19 41（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a5442a2b4ad0` · [字段定义](../../DATASET.md)*
