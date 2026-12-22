# mgorshkov/tinycoder-inference

⭐ 67 · C++ · MIT · 推送 2026-12-21 · [GitHub](https://github.com/mgorshkov/tinycoder-inference) · [官网](https://tinycoder.dev) · 个人维护

**面向 NVIDIA GPU 的本地 AI 推理引擎（C++/CUDA）**

TinyCoder AI VS Code 扩展与 OpenAI API 背后的本地推理引擎，本仓库仅含引擎本体：C++/CUDA 核心、头文件、测试与基准。支持从 GGUF 与 EXL3 检查点加载 Qwen、Gemma、GigaChat3.1 等多个模型家族并生成推理结果，提供混合量化、AMX/AVX-512/AVX2 CPU 加速与 CUDA GPU offload，支持混合部分卸载与 MoE 专家流式加载以适配显存不足场景。通过 build.sh 或 CMake 从源码构建，也可经 FetchContent 作为静态库嵌入。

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

- 从零实现的 C++/CUDA 内核，不链接 llama.cpp/ggml/PyTorch 等推理运行时
- 支持 GGUF 与 EXL3 检查点加载及混合量化
- 运行时 SIMD 调度（AMX/AVX-512/AVX2/标量回退）与 CUDA GPU offload
- 超显存模型的混合部分卸载与 MoE 专家流式加载

## 适用场景

- 在 NVIDIA RTX/数据中心 GPU 上本地运行 Qwen、Gemma 等 GGUF/EXL3 模型
- 将推理引擎以静态库形式嵌入自己的应用
- 在 8 GB 显存级别设备上通过部分卸载运行超显存模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # ⚡ TinyCoder Inference Engine for NVIDIA GPUs (Turing / Ampere / Ada / Hopper / Blackwell)
> L3: **High-performant local inference engine** behind the TinyCoder AI VS Code extension and the TinyCoder OpenAI API. T
> L5: The engine runs the **Qwen2.5** (`qwen2`), **Qwen3.5**, **Qwen3.6** and **Qwen3.8** (`qwen35` dense, `qwen35moe` mix

## 星数曲线

```mermaid
xychart-beta
    title "mgorshkov/tinycoder-inference 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-22"]
    y-axis "stars" 60 --> 68
    line [61, 62, 64, 66, 67, 67]
```

2026-12-07 61 → 2026-12-22 67（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b7f6437cbbf7` · [字段定义](../../DATASET.md)*
