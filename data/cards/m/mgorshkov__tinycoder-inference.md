# mgorshkov/tinycoder-inference

⭐ 69 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mgorshkov/tinycoder-inference) · [官网](https://tinycoder.dev) · 个人维护

**面向 NVIDIA GPU 的本地 AI 推理引擎（C++/CUDA 从零实现）**

为 TinyCoder VS Code 扩展与 TinyCoder OpenAI API 提供底层推理能力的独立引擎仓库，仅包含 C++/CUDA 核心、头文件、测试与基准。支持从 GGUF、EXL3 与 INT4 打包格式读取 Qwen、Gemma、GigaChat 等模型家族权重，提供混合量化、AMX/AVX-512/AVX2 CPU 加速与 CUDA GPU offload 引擎，GPU 覆盖 Turing 到 Blackwell 架构并在无可用 GPU 时回退 CPU。作者声明未链接 llama.cpp、ggml、PyTorch 等任何推理库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 GGUF、EXL3（trellis/mul1）与 packed INT4 目录读取权重的自实现加载器
- AMX/AVX-512/AVX2 CPU SIMD 加速，运行时自动指令集分发与 Scalar 回退
- CUDA GPU offload：cuBLAS fp16 与 int8 stream-K GEMM prefill、warp flash attention、CUDA graph 捕获
- 混合部分 offload 与 MoE 专家流式加载，支持超过 VRAM 的模型

## 适用场景

- 在 RTX 2080 Ti 到 RTX 5090 等消费级/数据中心 NVIDIA GPU 上本地运行量化 LLM
- 以静态库形式通过 FetchContent 嵌入到其他应用中
- 在 Jetson 等 aarch64 设备上运行推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **High-performant local inference engine** behind the TinyCoder AI VS Code extension and the TinyCoder OpenAI API. T
> L5: The engine runs the **Qwen2.5** (`qwen2`), **Qwen3.5**, **Qwen3.6** and **Qwen3.8** (`qwen35` dense, `qwen35moe` mix
> L51: - **CUDA Toolkit** ≥ 11.0 + nvcc — **install this if you have any NVIDIA GPU.** CMake enables the GPU offload autom

## 星数曲线

```mermaid
xychart-beta
    title "mgorshkov/tinycoder-inference 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 60 --> 70
    line [61, 62, 64, 66, 67, 68, 69, 69]
```

2026-12-07 61 → 2027-01-02 69（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `830bfea939a5` · [字段定义](../../DATASET.md)*
