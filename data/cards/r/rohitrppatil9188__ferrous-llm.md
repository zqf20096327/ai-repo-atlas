# rohitrppatil9188/ferrous-llm

⭐ 54 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/rohitrppatil9188/ferrous-llm) · 个人维护

**面向低显存笔记本的纯 Rust 本地 LLM 推理引擎**

从零实现的 Rust LLM 与稀疏 MoE 推理引擎，使用自定义 CUDA PTX 8.0 内核与 AVX-512/AVX2 CPU 路径，读取 GGUF 格式模型，提供交互聊天、单次推理与速度基准模式，聊天内置 /think、/stats、/clear 等命令。目标用户是在 4 GB VRAM / 16 GB RAM 的 Windows 低配笔记本上运行 25–51 GB 本地模型的用户。支持特定 MoE 与 Dense 架构（Qwen3/4-MoE、LFM2/2.5-MoE、gpt-oss、Llama/Mistral 等）及多种 K-quant 量化；暂不支持 CPU-only、AMD/Intel GPU、Linux/macOS 与视觉多模态模型。提供预编译 .exe 与源码编译两种运行方式，README 附带 BENCHMARKS_V2.md 等基准与遥测文档。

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

- 纯 Rust（0 外部 crate）+ 自定义 CUDA PTX 8.0 内核，编译为约 2.5 MB 单文件 .exe，无需 Python/PyTorch/CUDA Toolkit 运行
- 读取 GGUF 模型，支持 MoE（Qwen3/4-MoE、LFM2/2.5-MoE、gpt-oss）与 Dense（Llama/Mistral/Qwen2/3 等）架构及多种量化类型
- 自动检测 GPU 空闲 VRAM、系统 RAM（至 128 GB+）与 CPU SIMD 能力，跨盘分片流式加载（--ple）
- 内置 13 项单元测试验证套件，README 附基准命令与原始 JSON 遥测日志

## 适用场景

- 在 4 GB VRAM 笔记本上本地运行 8B 至 35B 级别的 GGUF 模型
- 需要不经 Python/CUDA Toolkit 直接运行单个 exe 做本地推理的场景
- 对 MoE 模型的显存与内存占用做遥测与基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Most AI tools either choke Windows RAM down to `0.00 GB` free when running 25 GB–51 GB models on a 4 GB VRAM / 16 GB
> L35: - *(Not supported yet: CPU-only PCs without an NVIDIA GPU, AMD/Intel GPUs, Mac / Apple Silicon, Linux, or Windows o
> L118: Because FerrousLLM is written **100% from scratch** (not a `llama.cpp` wrapper), it supports specific architecture

## 星数曲线

```mermaid
xychart-beta
    title "rohitrppatil9188/ferrous-llm 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 59
    line [3, 12, 19, 26, 37, 54]
```

2026-12-18 3 → 2026-12-23 54（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0862df7de635` · [字段定义](../../DATASET.md)*
