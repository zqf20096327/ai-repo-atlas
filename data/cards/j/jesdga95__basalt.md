# jesdga95/basalt

⭐ 9,988 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/jesdga95/basalt) · [官网](https://basaltllm.com) · 个人维护

**面向 NVIDIA Blackwell GPU 的本地大模型推理引擎**

Basalt 是一个本地大语言模型推理引擎，在 NVIDIA Blackwell GPU（sm_120/sm_121）上运行 Qwen、DeepSeek、Gemma 等多种模型，MoE 专家权重可放入系统内存以突破显存限制，支持多 GPU 与多档位量化（NVFP4/STQ）压缩包。服务端提供 OpenAI 与 Anthropic 兼容 API，支持图像、文档（PDF/文本）读取，部分模型支持视频输入（需 FFmpeg）。提供预编译包与源码构建两种方式，内置 basalt doctor 诊断工具与 Web UI。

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

- 支持 OpenAI 与 Anthropic 兼容 API 的本地推理服务
- MoE 专家权重溢出到系统内存，支持多 GPU 分摊
- STQ-Trellis 混合比特率量化（1.50-4.00 bpw）降低显存/内存占用
- basalt doctor 一行诊断缺失的驱动/GPU/cuBLAS/Python 包

## 适用场景

- 在没有 API 依赖的本地环境运行大语言模型
- 在 DGX Spark/RTX Spark 等 Blackwell 设备上部署推理服务
- 显存不足时借助系统内存运行 MoE 大模型
- 为本地应用提供 OpenAI 兼容的推理接口

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Basalt is a local inference engine for large language models: **Qwen3.8-Flash-Next**, **DeepSeek-V4.1-Flash**, **Qwe
> L4: on an NVIDIA Blackwell GPU (sm_120) on Linux and Windows x64, and on the integrated Blackwell of the DGX Spark and t
> L6: (the experts of a mixture-of-experts model) in system RAM, and optionally on more GPUs. The server speaks the OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "jesdga95/basalt 星数(近 7 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 8421 --> 10130
    line [8563, 8843, 9155, 9391, 9595, 9784, 9988]
```

2026-12-20 8,563 → 2026-12-26 9,988（+1,425）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `096822f7460f` · [字段定义](../../DATASET.md)*
