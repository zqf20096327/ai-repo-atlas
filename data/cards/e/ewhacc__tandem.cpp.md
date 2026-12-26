# ewhacc/tandem.cpp

⭐ 304 · C++ · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ewhacc/tandem.cpp) · 个人维护

**llama.cpp fork：让远超显存与内存的 MoE 模型在单机上本地运行**

基于 llama.cpp 0a069810e 的独立 fork，通过专家缓存机制运行超出 GPU 与 RAM 容量的 MoE 模型：高频专家驻留 VRAM 缓存，CPU 计算部分缺失专家，其余从 RAM 或 SSD 读取。支持 llama.cpp 兼容的任何 MoE 模型，面向单用户场景；提供 tandem-run.py 启动器与 tandem-server（llama-server 加默认参数），服务 OpenAI 兼容 API。需源码编译，支持 NVIDIA CUDA 与 AMD ROCm；多并发流服务场景引导改用 Tandem-vLLM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- VRAM 专家缓存 + CPU/RAM/SSD 分层读取，运行超过显存与内存容量的 MoE 模型
- tandem-server 读取模型文件与 GPU/RAM/核心数自动补全 llama-server 参数
- 模型超出 RAM 时逐层处理 prompt（layer-major），每个专家约只读一次
- 同时提供 CUDA 与 HIP/ROCm 构建，AMD 上由 tandem-server 自动命名 GPU

## 适用场景

- 在消费级显卡 + 有限内存的 PC 上本地运行 22–300+ GB 的 MoE 模型
- 单用户本地推理，通过 OpenAI 兼容 API 调用
- 在 RTX 5050/5060 等 8 GB 卡上运行量化 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: tandem.cpp is a fork of llama.cpp that runs MoE models much larger than your
> L4: GPU, and larger than your RAM too. The most-used experts sit in a VRAM cache, the CPU computes a share of the misses
> L62: For a big card serving many concurrent streams, use Tandem-vLLM instead.

## 星数曲线

```mermaid
xychart-beta
    title "ewhacc/tandem.cpp 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 137 --> 319
    line [152, 157, 161, 171, 174, 175, 176, 184, 187, 189, 190, 191, 193, 194, 196, 211, 238, 266, 275, 282, 287, 293, 294, 299, 302, 304]
```

2026-11-27 152 → 2026-12-26 304（+152）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `aac24e24215e` · [字段定义](../../DATASET.md)*
