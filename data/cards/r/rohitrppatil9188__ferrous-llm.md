# rohitrppatil9188/ferrous-llm

⭐ 146 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/rohitrppatil9188/ferrous-llm) · 个人维护

**纯 Rust 零依赖的本地 LLM 推理引擎，面向低显存笔记本**

以纯 Rust（0 外部 crate）加自定义 CUDA PTX 内核与 AVX-512 指令从零实现的 LLM 与稀疏 MoE 推理引擎，编译为约 3.2 MB 单二进制，运行时不需要 Python、PyTorch 或 CUDA Toolkit。读取 GGUF 格式模型，支持 13 种架构与 23 种量化，提供交互式 chat、benchmark 模式及三层逐专家内存引擎（GPU VRAM/内存/NVMe 流式）。README 以 llama.cpp 与 Ollama 作为基准给出对比数据；不支持无 NVIDIA GPU 的机器及多模态输入。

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

- 纯 Rust 零依赖，编译为约 3.2 MB 单二进制，运行无需 CUDA Toolkit
- 支持 13 种模型架构与 23 种 GGUF 量化（含 9 种低显存 I-quant）
- 三层逐专家内存引擎：GPU VRAM、系统内存与 NVMe 直读（O_DIRECT/FILE_FLAG_NO_BUFFERING）
- chat 模式提供 /think、/stats、/clear 等命令，支持跨盘拆分流式（--ple）

## 适用场景

- 在 4–8 GB 显存的笔记本上本地运行 16–51 GB 的 GGUF 模型
- 对 GGUF 模型做速度与 TTFT 基准测试
- 在保持系统内存余量的同时进行多轮对话

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **A custom, from-scratch Rust AI engine built to run huge local LLMs fast on normal low-VRAM laptops (4 GB–8 GB GPU)
> L5: Most AI tools either choke OS RAM down to `0.00 GB` free when running 16 GB–51 GB models on a 4 GB VRAM / 16 GB RAM 
> L7: - **Tiny & Zero Setup:** Compiles to a single **`~3.2 MB` binary** — no Python, no PyTorch, no Ollama, no `llama.cpp

## 星数曲线

```mermaid
xychart-beta
    title "rohitrppatil9188/ferrous-llm 星数(近 14 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 114
    line [3, 12, 19, 26, 37, 54, 61, 64, 69, 71, 73, 75, 104, 104]
```

2026-12-18 3 → 2027-01-02 104（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e3c37404d20a` · [字段定义](../../DATASET.md)*
