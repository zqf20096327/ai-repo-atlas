# rizagp/inferzero

⭐ 199 · C++ · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/rizagp/inferzero) · [官网](https://rizagp.github.io/inferzero/) · 个人维护

**在 Intel 集成显卡上本地运行 LLM 的 C++ 推理引擎**

用 C++ 基于 Level Zero 编写的 Intel iGPU/独立 Arc 显卡推理引擎，直接加载 GGUF 文件，提供 OpenAI/Anthropic/Ollama 兼容 API 及带网页搜索与语音对话的 Web UI，可一条命令接入 Pi 编码 agent。机制上按 int8 DP4a 构建矩阵乘、MoE 专家从 SSD 流式缓存、带 MTP/DFlash2 投机解码；每模型对照独立 f32 CPU 实现校验准确率并测量 perplexity。支持 Windows 11 与 Linux（Ubuntu 24.04+），无需编译器或 Python；离散 Arc 卡为实验性支持。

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

- 直接加载 GGUF，提供 OpenAI/Anthropic/Ollama 兼容 API 与 Web UI
- MoE 专家从 SSD 流入 GPU 缓存，可运行超出显存的模型
- MTP/DFlash2 投机解码，输出与普通解码逐字一致
- Web UI 支持网页搜索、语音对话、PDF/图片 OCR 与转录

## 适用场景

- 在无独立显卡的 Intel Core Ultra 笔记本上本地运行 LLM
- 为编码 agent 提供本地推理后端
- 在 Arc 独显上跑多卡切分的模型推理
- 通过 Web UI 做语音对话与会议转录摘要

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Fast local LLMs on an Intel laptop iGPU.** A from-scratch inference engine for **Intel integrated GPUs
> L5: C++ on **Level Zero**. It loads GGUF files directly, serves an **OpenAI-, Anthropic- and Ollama-compatible API with

## 星数曲线

```mermaid
xychart-beta
    title "rizagp/inferzero 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 88 --> 209
    line [98, 99, 102, 104, 111, 113, 121, 126, 130, 134, 140, 143, 149, 153, 157, 162, 165, 169, 174, 176, 181, 185, 187, 191, 197, 199, 199]
```

2026-11-26 98 → 2026-12-25 199（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `54598fdfa5d7` · [字段定义](../../DATASET.md)*
