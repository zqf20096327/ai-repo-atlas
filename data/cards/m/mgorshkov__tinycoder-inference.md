# mgorshkov/tinycoder-inference

⭐ 69 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mgorshkov/tinycoder-inference) · [官网](https://tinycoder.dev) · 个人维护

**面向 NVIDIA GPU 的本地 C++/CUDA 推理引擎**

为 TinyCoder VS Code 扩展与 TinyCoder OpenAI API 提供动力的本地推理引擎，本仓库仅含引擎本体：C++/CUDA 核心代码、头文件、测试与基准。支持从 GGUF、EXL3 及 INT4 打包格式读取多种模型家族权重，提供混合量化、AMX/AVX-512/AVX2 CPU 加速（运行时 SIMD 分派）与 CUDA GPU offload 引擎。从零编写、无第三方推理库依赖，仅依赖 CMake、GoogleTest 与 CUDA Toolkit/cuBLAS。通过 build.sh 或手动 CMake 从源码构建，也可经 FetchContent 作为库嵌入。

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

- 支持 GGUF、EXL3（trellis/mul1）与 packed INT4 权重加载与混合量化
- CUDA GPU offload：cuBLAS fp16 GEMM、int8 stream-K GEMM、warp flash attention、CUDA graph 捕获
- 运行时 SIMD 分派：AMX/AVX-512/AVX2/Scalar 自动检测，OpenMP 多线程
- 混合部分 offload 与 MoE expert 流式两种超显存模式

## 适用场景

- 在 RTX 2080 Ti 至 RTX 5090 等 NVIDIA GPU 上本地运行大模型推理
- 将引擎作为静态库通过 FetchContent 嵌入自有应用
- 在 x86-64 或 Jetson aarch64 上构建 CPU-only 或 GPU offload 版本

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **High-performant local inference engine** behind the TinyCoder AI VS Code extension and the TinyCoder OpenAI API. T
> L5: The engine runs the **Qwen2.5** (`qwen2`), **Qwen3.5**, **Qwen3.6** and **Qwen3.8** (`qwen35` dense, `qwen35moe` mix
> L11: call llama.cpp, ggml, Candle, PyTorch, ExLlamaV3, or any other inference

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `478b8d761945` · [字段定义](../../DATASET.md)*
