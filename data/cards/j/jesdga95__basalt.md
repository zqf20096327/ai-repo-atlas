# jesdga95/basalt

⭐ 9,391 · C++ · MIT · 推送 2026-12-22 · [GitHub](https://github.com/jesdga95/basalt) · [官网](https://basaltllm.com) · 个人维护

**面向 NVIDIA Blackwell GPU 的本地大模型推理引擎**

Basalt 是一个在 NVIDIA Blackwell GPU（sm_120，含 DGX Spark/RTX Spark 的 sm_121 集成 GPU）上本地运行大语言模型的推理服务器，支持 12 个模型，可将装不下 VRAM 的 MoE 专家权重放入系统内存，可选多 GPU。服务器以 OpenAI 与 Anthropic 兼容 API 提供服务，带 Web UI、doctor 诊断命令、多 GPU 拆分模式、图像/视频输入（需 FFmpeg）与文档读取。安装途径为发布版预编译压缩包或 CMake 源码构建，模型权重包从 Hugging Face 下载。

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

- 支持 OpenAI 与 Anthropic 兼容 API 的本地推理服务器
- 针对 Blackwell（sm_120/sm_121）GPU，MoE 专家权重可溢出到系统内存
- basalt doctor 一行诊断缺失的驱动、GPU、cuBLAS 与依赖
- 支持图像与视频输入（--vision 加 FFmpeg）与多 GPU 拆分模式

## 适用场景

- 在 Blackwell 显卡上本地运行 Qwen、DeepSeek 等大模型
- 用 VRAM 放不下的 MoE 模型，把专家权重放到系统内存跑
- 给本地开发环境提供 OpenAI 兼容的推理后端
- 在 DGX Spark/GB10 等集成 Blackwell 设备上做本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Basalt is a local inference engine for large language models: **Qwen3.8-Flash-Next**, **DeepSeek-V4.1-Flash**, **Qwe
> L6: (the experts of a mixture-of-experts model) in system RAM, and optionally on more GPUs. The server speaks the OpenAI
> L22: - Linux x86-64 with AVX2, or Windows 10 1903+ x64, with an NVIDIA Blackwell GPU (compute capability 12.0) (platform

## 星数曲线

```mermaid
xychart-beta
    title "jesdga95/basalt 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 8481 --> 9473
    line [8563, 8843, 9155, 9391]
```

2026-12-20 8,563 → 2026-12-23 9,391（+828）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d1bd2fcb7567` · [字段定义](../../DATASET.md)*
