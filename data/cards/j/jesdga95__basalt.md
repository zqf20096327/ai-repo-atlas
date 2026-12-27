# jesdga95/basalt

⭐ 10,198 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/jesdga95/basalt) · [官网](https://basaltllm.com) · 个人维护

**面向 NVIDIA Blackwell GPU 的本地 LLM 推理引擎**

本地大模型推理服务器，运行于 NVIDIA Blackwell GPU（sm_120/sm_121，含 DGX Spark 与 RTX Spark），支持多款 MoE 模型；超出显存的专家权重放入系统内存，可选多 GPU。服务器提供 OpenAI 与 Anthropic 兼容 API、Web UI、`basalt doctor` 环境诊断、多模态文档（PDF/文本）与视频读取（需 --vision 与 FFmpeg）。提供预编译压缩包（uv sync 初始化 Python 环境）与 CMake 源码构建两条路径，Linux/Windows x64 与 Arm64 可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI 与 Anthropic 兼容 API，附 /docs、/redoc 自带 API 文档
- MoE 专家权重可驻留系统内存，支持单卡/多卡 split/peer 模式
- basalt doctor 一行诊断驱动、GPU、cuBLAS、Python 包缺失项
- 读取 PDF/文本与视频输入（NVDEC GPU 解码或 CPU 解码）

## 适用场景

- 在 Blackwell 显卡本地运行大模型并通过 OpenAI 兼容 API 接入应用
- 在 DGX Spark/RTX Spark 设备上搭建本地推理服务
- 显存不足时用系统内存承载 MoE 专家权重运行大模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Basalt is a local inference engine for large language models: **Qwen3.8-Flash-Next**, **DeepSeek-V4.1-Flash**, **Qwe
> L6: (the experts of a mixture-of-experts model) in system RAM, and optionally on more GPUs. The server speaks the OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "jesdga95/basalt 星数(近 8 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 8400 --> 10361
    line [8563, 8843, 9155, 9391, 9595, 9784, 9988, 10198]
```

2026-12-20 8,563 → 2026-12-27 10,198（+1,635）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6cbfb1e16eea` · [字段定义](../../DATASET.md)*
