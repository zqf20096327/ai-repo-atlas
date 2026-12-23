# 1picassoai/kraits

⭐ 25 · Rust · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/1picassoai/kraits) · 个人维护

**在 8GB 显卡/16GB Mac 上无损运行更大 MoE 模型的推理工具**

基于 llama.cpp 构建的 MoE 大模型本地推理工具：指向磁盘上已有的 GGUF 模型文件（Ollama、LM Studio、Hugging Face 缓存或下载目录），通过 VRAM/Metal expert banking 机制无损运行超出显存的 MoE 模型。提供 Windows CUDA 版（免装 CUDA Toolkit）与 macOS Apple Silicon 版（DMG），支持 gemma4、qwen3moe、mixtral、deepseek 等多种 MoE 架构，稠密模型回退到标准 llama.cpp。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- VRAM/Metal expert banking 实现 100% 无损运行大尺寸 MoE GGUF
- 复用本地已有模型文件（Ollama/LM Studio/HF 缓存），无需重新下载
- 支持 gemma4、qwen3moe、gpt-oss、glm4moe、mixtral、deepseek 等 MoE 架构
- Windows 提供 zip 安装包，macOS 提供 DMG 一键安装

## 适用场景

- 在 8GB 显存的 RTX 显卡上无损运行 20B+ 级 MoE 模型
- 在 16GB 统一内存的 Apple Silicon Mac 上运行 80B 级模型
- 直接加载电脑上已有的 GGUF 模型文件进行本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: > **One engine. Any supported MoE GGUF.** Point Kraits at the model already on your SSD (Ollama, LM Studio, Hugging 
> L11: |**Windows (NVIDIA CUDA)**|**8 GB+ VRAM** (RTX 20 / 30 / 40 / 50, zero CUDA Toolkit install)|**Gemma 4 26B (`14.25 
> L22: Built on `llama.cpp` (`MIT`) + Kraits engine (`Apache 2.0`).

## 星数曲线

```mermaid
xychart-beta
    title "1picassoai/kraits 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-22", "2026-12-23"]
    y-axis "stars" 19 --> 26
    line [20, 24, 25, 25]
```

2026-11-24 20 → 2026-12-23 25（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9ac4a27e6d36` · [字段定义](../../DATASET.md)*
