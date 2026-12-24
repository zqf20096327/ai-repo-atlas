# rizagp/inferzero

⭐ 199 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/rizagp/inferzero) · [官网](https://rizagp.github.io/inferzero/) · 个人维护

**Intel 核显上运行本地 LLM 的 C++ 推理引擎**

以 C++ 基于 Level Zero 编写的推理引擎，面向 Intel 集成显卡（Xe-LPG/Xe2/Xe3）及实验性支持独立 Arc 显卡，直接加载 GGUF 模型文件，提供 OpenAI、Anthropic、Ollama 兼容 API 与 Web UI（含联网搜索、语音对话、PDF/图片 OCR、转写）。通过 MoE 专家流式读取支持超出显存的模型，采用投机解码，并以 f32 参考实现校验精度。Windows/Linux 提供预编译包，无需编译器与 Python。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 OpenAI/Anthropic/Ollama API 的服务器与 Web UI（搜索、语音、转写）
- MoE 专家从 SSD 流式载入，支持大于显存的模型（如 52 GB 专家模型）
- MTP 与 DFlash2 投机解码，输出与普通解码逐字一致
- 每个模型对照 f32 CPU 参考实现校验精度，同提示逐位确定

## 适用场景

- 在带 Intel 核显的笔记本上本地运行 35B 级 LLM
- 接入 Pi 等编码 agent 做本地推理后端
- 通过 Web UI 做语音对话与音视频转写摘要

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Fast local LLMs on an Intel laptop iGPU.** A from-scratch inference engine for **Intel integrated GPUs
> L5: C++ on **Level Zero**. It loads GGUF files directly, serves an **OpenAI-, Anthropic- and Ollama-compatible API with

## 星数曲线

```mermaid
xychart-beta
    title "rizagp/inferzero 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 76 --> 210
    line [87, 98, 99, 102, 104, 111, 113, 121, 126, 130, 134, 140, 143, 149, 153, 157, 162, 165, 169, 174, 176, 181, 185, 187, 191, 197, 199]
```

2026-11-25 87 → 2026-12-24 199（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `21de0b0a7add` · [字段定义](../../DATASET.md)*
