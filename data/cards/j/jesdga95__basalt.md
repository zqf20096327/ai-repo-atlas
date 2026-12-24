# jesdga95/basalt

⭐ 9,595 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jesdga95/basalt) · [官网](https://basaltllm.com) · 个人维护

**针对 NVIDIA Blackwell GPU 的本地 LLM 推理引擎**

Basalt 是一个在 NVIDIA Blackwell GPU（sm_120/sm_121）上运行大型语言模型的本地推理引擎，支持 Linux/Windows x64 与 Arm64（DGX Spark、RTX Spark）。它通过 OpenAI 和 Anthropic 兼容 API 提供服务，MoE 模型装不进显存的专家权重可放系统内存，并支持多 GPU。模型包从 Hugging Face 下载，支持图像与视频输入（视频需 FFmpeg）。构建需 CMake 3.30+/Ninja/GCC 13+ 或 Visual Studio 2022+，预编译包需要 glibc 2.38。目标用户为拥有 Blackwell 硬件的本地部署用户。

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

- 提供 OpenAI 与 Anthropic 兼容 API 的本地推理服务器
- MoE 专家权重可放系统内存，支持多 GPU（split/peer 模式）
- 支持图像与视频输入（视频需 FFmpeg 与 --vision）
- 自带 basalt doctor 诊断驱动、GPU、cuBLAS、Python 包缺失项

## 适用场景

- 在 Blackwell GPU 上本地部署并服务大语言模型
- 通过 OpenAI 兼容 API 接入本地模型做对话
- 在 VRAM 不足时用系统内存承载 MoE 专家权重
- 本地处理含图像/视频输入的多模态请求

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Basalt is a local inference engine for large language models: **Qwen3.8-Flash-Next**, **DeepSeek-V4.1-Flash**, **Qwe
> L22: - Linux x86-64 with AVX2, or Windows 10 1903+ x64, with an NVIDIA Blackwell GPU (compute capability 12.0) (platform
> L109: Send the first message with the OpenAI-compatible API:

## 星数曲线

```mermaid
xychart-beta
    title "jesdga95/basalt 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 8460 --> 9698
    line [8563, 8843, 9155, 9391, 9595]
```

2026-12-20 8,563 → 2026-12-24 9,595（+1,032）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `048d72e9f9a9` · [字段定义](../../DATASET.md)*
