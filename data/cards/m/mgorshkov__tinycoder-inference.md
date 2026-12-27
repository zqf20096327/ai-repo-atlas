# mgorshkov/tinycoder-inference

⭐ 67 · C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mgorshkov/tinycoder-inference) · [官网](https://tinycoder.dev) · 个人维护

**面向 NVIDIA GPU 的本地推理引擎，供开发者嵌入与运行量化模型**

从零实现的 C++/CUDA 推理引擎，只含核心、头文件、测试与基准。读取 GGUF 或 EXL3 检查点，运行 Qwen、Gemma、GigaChat 等模型家族，支持混合量化、AMX/AVX-512/AVX2 CPU 加速与 CUDA GPU offload（含混合部分 offload 与 MoE 专家流式加载）。不依赖 llama.cpp、ggml、PyTorch 等推理库；作为静态库通过 CMake FetchContent 被嵌入，为 TinyCoder VS Code 扩展与 OpenAI API 提供底层运行时。构建需 C++20 编译器与 CMake，CUDA Toolkit 为强烈推荐项。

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

- 从零实现 C++/CUDA 内核，无 llama.cpp/ggml/PyTorch 等推理库依赖
- 支持 GGUF 与 EXL3（trellis/mul1）检查点及混合量化
- CUDA GPU offload：flash attention、int8 GEMM、CUDA graph 捕获、CPU 自动回退
- 运行时 SIMD 分派：AMX/AVX-512/AVX2/Scalar，aarch64（Jetson）标量路径

## 适用场景

- 在受限硬件上本地运行量化 LLM 检查点
- 通过 FetchContent 将引擎嵌入自己的应用或编辑器扩展
- 在 Turing 到 Blackwell 各代 NVIDIA GPU 上做推理与基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **High-performant local inference engine** behind the TinyCoder AI VS Code extension and the TinyCoder OpenAI API. T
> L11: call llama.cpp, ggml, Candle, PyTorch, ExLlamaV3, or any other inference
> L141: - **Enabled by default** in builds compiled with `ENABLE_CUDA=ON`; all layers offloaded; automatic fallback to CPU

## 星数曲线

```mermaid
xychart-beta
    title "mgorshkov/tinycoder-inference 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-27"]
    y-axis "stars" 60 --> 68
    line [61, 62, 64, 66, 67, 67]
```

2026-12-07 61 → 2026-12-27 67（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9ab154c9f076` · [字段定义](../../DATASET.md)*
