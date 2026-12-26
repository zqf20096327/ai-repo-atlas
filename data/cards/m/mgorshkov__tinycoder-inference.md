# mgorshkov/tinycoder-inference

⭐ 67 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mgorshkov/tinycoder-inference) · [官网](https://tinycoder.dev) · 个人维护

**NVIDIA GPU 上的本地 C++/CUDA 推理引擎，从 GGUF/EXL3 运行 Qwen 等模型**

完全从零实现的 C++/CUDA 推理引擎，不链接 llama.cpp、ggml、PyTorch 等任何推理运行时；从 GGUF 或 EXL3 检查点加载 Qwen、Gemma 4、GigaChat3.1 等模型家族，支持混合量化、AMX/AVX-512/AVX2 CPU 加速（运行时 SIMD 分派）和 CUDA GPU offload，覆盖 Turing 到 Blackwell 及数据中心 GPU。以静态库形式供 TinyCoder VS Code 扩展经 FetchContent 嵌入，也可独立构建运行与基准测试。构建目标为 Linux x86-64/aarch64，不支持 MSVC。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从零实现的 C++/CUDA 内核，无推理库依赖
- GGUF 与 EXL3 检查点加载，支持混合量化（如 1.60 bpw）
- CUDA GPU offload：全模型/混合部分 offload、CUDA graph 捕获、int8 KV 存储
- AMX/AVX-512/AVX2 运行时 SIMD 分派与 OpenMP CPU 并行

## 适用场景

- 在本地 NVIDIA GPU 上运行 GGUF/EXL3 量化模型
- 为 TinyCoder VS Code 扩展提供推理后端
- 在 RTX 2080 Ti 到 H100/RTX 5090 等卡上做推理基准测试
- 在 Jetson Orin 等 aarch64 设备上做 GPU 推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **High-performant local inference engine** behind the TinyCoder AI VS Code extension and the TinyCoder OpenAI API. T
> L5: The engine runs the **Qwen2.5** (`qwen2`), **Qwen3.5**, **Qwen3.6** and **Qwen3.8** (`qwen35` dense, `qwen35moe` mix
> L17: **GPU support.** The CUDA engine runs natively on **Turing, Ampere, Ada, Hopper

## 星数曲线

```mermaid
xychart-beta
    title "mgorshkov/tinycoder-inference 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-26"]
    y-axis "stars" 60 --> 68
    line [61, 62, 64, 66, 67, 67]
```

2026-12-07 61 → 2026-12-26 67（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `10532eb9bff6` · [字段定义](../../DATASET.md)*
