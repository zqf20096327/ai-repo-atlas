# jesdga95/basalt

⭐ 9,784 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jesdga95/basalt) · [官网](https://basaltllm.com) · 个人维护

**面向 NVIDIA Blackwell GPU 的本地 LLM 推理引擎**

本地大模型推理引擎，运行于 NVIDIA Blackwell GPU（sm_120/121，含 DGX Spark 与 RTX Spark），支持 Linux/Windows x64 与 Arm64。MoE 模型放不进 VRAM 的专家权重放在系统内存，并可选多卡。服务端提供 OpenAI 与 Anthropic 兼容 API、OpenAPI 文档、web UI 与 basalt doctor 自检；支持文档（PDF/文本）与部分模型的图像、视频输入。提供预编译包（uv sync 建 Python 环境）或 CMake 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 兼容 API 的本地推理服务
- MoE 专家权重溢出到系统内存的显存/内存分配机制
- basalt doctor 一行式自检（驱动、GPU、cuBLAS、Python 包）
- 文档/图像/视频输入与 STQ 压缩权重包（NVFP4）

## 适用场景

- 在 Blackwell GPU 机器上本地运行 Qwen/DeepSeek 等模型
- 为本地开发环境提供 OpenAI 兼容的推理 API
- 显存不足时用系统内存跑 MoE 大模型
- 多 GPU 拆分运行超大上下文模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Basalt is a local inference engine for large language models: **Qwen3.8-Flash-Next**, **DeepSeek-V4.1-Flash**, **Qwe
> L6: (the experts of a mixture-of-experts model) in system RAM, and optionally on more GPUs. The server speaks the OpenAI
> L22: - Linux x86-64 with AVX2, or Windows 10 1903+ x64, with an NVIDIA Blackwell GPU (compute capability 12.0) (platform

## 星数曲线

```mermaid
xychart-beta
    title "jesdga95/basalt 星数(近 6 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 8441 --> 9906
    line [8563, 8843, 9155, 9391, 9595, 9784]
```

2026-12-20 8,563 → 2026-12-25 9,784（+1,221）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4620299ce88c` · [字段定义](../../DATASET.md)*
