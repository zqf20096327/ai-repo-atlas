# mgorshkov/tinycoder-inference

⭐ 67 · C++ · MIT · 推送 2026-12-13 · [GitHub](https://github.com/mgorshkov/tinycoder-inference) · [官网](https://tinycoder.dev) · 个人维护

**面向 NVIDIA GPU 的本地推理引擎，支撑 TinyCoder 扩展与 API**

用 C++/CUDA 从零实现的本地推理引擎，仓库只含引擎本体（核心、头文件、测试与基准），作为 TinyCoder AI VS Code 扩展与 TinyCoder OpenAI API 的底层。读取 GGUF 与 EXL3 检查点，运行 Qwen2.5/Qwen3.x、Gemma 4、GigaChat3.1 等模型族，支持混合量化、AMX/AVX-512/AVX2 CPU 加速与 CUDA GPU offload。限制：仅支持 Linux 上 GCC/Clang（不支持 MSVC），无 CUDA Toolkit 时仅能 CPU 运行且速度显著下降；不依赖任何第三方推理库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从零实现的 C++/CUDA 内核，不链接 llama.cpp/ggml 等推理运行时
- CUDA GPU offload 覆盖 Turing 至 Blackwell/Rubin 架构，含 PTX JIT 前向兼容与 CPU 回退
- 支持 GGUF 与 EXL3 检查点及混合量化
- AMX/AVX-512/AVX2 运行时 SIMD 分发与 OpenMP 并行

## 适用场景

- 为 TinyCoder VS Code 扩展提供本地模型推理能力
- 在 NVIDIA 消费级/数据中心 GPU 上本地运行 GGUF/EXL3 模型
- 将引擎以静态库形式嵌入自己的 C++ 项目（FetchContent）

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **High-performant local inference engine** behind the TinyCoder AI VS Code extension and the TinyCoder OpenAI API. T
> L11: call llama.cpp, ggml, Candle, PyTorch, ExLlamaV3, or any other inference

## 星数曲线

```mermaid
xychart-beta
    title "mgorshkov/tinycoder-inference 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 60 --> 68
    line [61, 62, 64, 66, 67, 67]
```

2026-12-07 61 → 2026-12-15 67（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `22b5603aa521` · [字段定义](../../DATASET.md)*
