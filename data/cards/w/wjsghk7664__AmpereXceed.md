# wjsghk7664/AmpereXceed

⭐ 18 · Cuda · MIT · 推送 2026-12-26 · [GitHub](https://github.com/wjsghk7664/AmpereXceed) · [官网](https://wjsghk7664.github.io/CUDAXceed/) · 个人维护

**面向 Ampere GPU 的 C++20/CUDA LLM 推理引擎与 HTTP 服务**

以 C++20/CUDA 编写的独立推理引擎，仅针对 NVIDIA Ampere 架构（sm_80/sm_86：A100、解锁版 CMP 170HX、RTX 30 系、A40/A6000）。支持 qwen4exp、mistral5、gemma4 等 MoE 模型的原生内核，提供 FITQ-128 与 .fitq 权重格式及标准 GGUF，内置 DFlash/DFlash2/DMTP 推测解码、AVX2/mmap CPU offload、LoRA 热加载，并启动 OpenAI/Anthropic/Ollama 兼容的 HTTP 服务端。Linux 提供便携 tarball，构建需 CUDA 12.9/13.x 与 CMake/Ninja。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Anthropic/Ollama 兼容 HTTP 服务端（/v1/embeddings、/v1/lora、模型热交换）
- FITQ-128 / .fitq 权重格式与标准 GGUF 内核
- DFlash2/DMTP/MTP 推测解码与 AVX2/零拷贝 mmap CPU offload
- 多模态支持：Pixtral ViT 与 Gemma 4 SigLIP 视觉编码器

## 适用场景

- 在 A100 / RTX 3090 等 Ampere 卡上本地运行 MoE 大模型
- 通过兼容 API 为应用提供本地推理服务
- 量化低比特（4.2bpw 等）部署并做 CPU offload

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L10: **AmpereXceed** is a standalone C++20/CUDA inference engine specialized for **NVIDIA Ampere (`sm_80` + `sm_86`)**.
> L16: - **Offloading & Serving**: **AVX2 / zero-copy `mmap` CPU offloading**, `--lang-guard`, and an OpenAI/Anthropic/Oll

## 星数曲线

```mermaid
xychart-beta
    title "wjsghk7664/AmpereXceed 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 10 --> 19
    line [11, 13, 14, 16, 18]
```

2026-12-23 11 → 2026-12-27 18（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `37267be5fb96` · [字段定义](../../DATASET.md)*
