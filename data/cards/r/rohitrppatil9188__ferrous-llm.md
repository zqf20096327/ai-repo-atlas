# rohitrppatil9188/ferrous-llm

⭐ 37 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/rohitrppatil9188/ferrous-llm) · 个人维护

**在 4GB 显存笔记本上本地运行大 GGUF 模型的 Rust 推理引擎**

从零实现的纯 Rust（0 外部 crate）LLM 推理引擎，结合自写 CUDA PTX 内核与 AVX-512 指令，面向低显存 Windows 笔记本。采用三层专家显存管理（GPU/RAM/SSD 流式），可将超过物理内存的 25–51GB GGUF MoE 模型从 SSD 直接流式运行。支持交互聊天、单条推理、基准测试及 /think、/stats 等聊天命令。限制：仅支持特定模型架构与量化类型，需 NVIDIA GPU 与 64 位 Windows，暂不支持 CPU-only、AMD/Intel GPU、Linux/macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 从零实现（0 外部 crate）+ 自写 CUDA PTX 与 AVX-512 内核
- 三层专家显存引擎，SSD 直接流式加载超内存模型
- 预编译 2.48MB exe，运行时无需 CUDA Toolkit / Python / PyTorch
- 支持 MoE（Qwen3/4、LFM2.5、gpt-oss）与 Dense（Llama/Mistral/Qwen）架构及多种 K-quant 量化

## 适用场景

- 在没有大显存的 Windows 笔记本上本地聊天运行 8B–30B 模型
- 从 SSD 流式运行超过物理内存的大体积 GGUF 模型
- 对 MoE 模型做本地 tokens/sec 基准测试

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **A custom, from-scratch Rust AI engine built to run huge local LLMs fast on normal low-VRAM laptops (4 GB GPU + 16 
> L5: Most AI tools like Ollama or `llama.cpp` slow down to a crawl—or crash with Out-of-Memory errors—when you try to run
> L117: Because FerrousLLM is written **100% from scratch** (not a `llama.cpp` wrapper), it supports specific architecture

## 星数曲线

```mermaid
xychart-beta
    title "rohitrppatil9188/ferrous-llm 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 40
    line [3, 12, 19, 26, 37]
```

2026-12-18 3 → 2026-12-22 37（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `12a250cc274d` · [字段定义](../../DATASET.md)*
