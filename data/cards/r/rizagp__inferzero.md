# rizagp/inferzero

⭐ 225 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/rizagp/inferzero) · [官网](https://rizagp.github.io/inferzero/) · 个人维护

**Intel 核显/Arc GPU 上运行本地 GGUF LLM 的推理引擎**

用 C++ 基于 Level Zero 编写的本地 LLM 推理引擎，面向 Core Ultra 集成显卡（Meteor/Arrow/Lunar/Panther Lake）与 Arc A/B 系列显卡。直接加载 GGUF 文件，提供兼容 OpenAI、Anthropic、Ollama 的 API 与带网页搜索、语音对话的 Web UI，可一条命令接入 Pi 编码 agent。支持 MoE 专家流式加载（模型可大于显存）、投机解码、确定性输出、PDF/图像 OCR、长文档分节阅读。Windows/Linux 提供预编译包，无需编译器与 Python。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接加载 GGUF，提供 OpenAI/Anthropic/Ollama 兼容 API 与 Web UI
- MoE 专家从 SSD 流式载入 GPU 缓存，可运行大于显存的模型
- MTP/DFlash2 投机解码，每步最多猜 7 个 token 且输出与普通解码一致
- 内置 Qwen3-ASR 语音转写、Xiaomi-OCR-0 的 PDF/图像 OCR

## 适用场景

- 在 Core Ultra 笔记本或 Arc 显卡上本地运行 GGUF 格式大模型
- 给 Pi 编码 agent 提供本地推理后端
- 通过 Web UI 进行带网页搜索与语音对话的本地问答
- 用手机经 Cloudflare Tunnel 远程访问家中模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Fast local LLMs on Intel GPUs.** A from-scratch inference engine for **the integrated graphics of Core Ultra lapto
> L5: C++ on **Level Zero**. It loads GGUF files directly, serves an **OpenAI-, Anthropic- and Ollama-compatible API with
> L16: - **Prompts 2.7-7.4x faster than llama.cpp** (Vulkan / SYCL) on the same GGUF files and laptop, by building every

## 星数曲线

```mermaid
xychart-beta
    title "rizagp/inferzero 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 102 --> 236
    line [113, 121, 126, 130, 134, 140, 143, 149, 153, 157, 162, 165, 169, 174, 176, 181, 185, 187, 191, 197, 199, 202, 205, 210, 220, 225]
```

2026-12-02 113 → 2027-01-01 225（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `c3e78e89e5a5` · [字段定义](../../DATASET.md)*
