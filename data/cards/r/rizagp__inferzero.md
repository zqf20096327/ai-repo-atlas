# rizagp/inferzero

⭐ 220 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/rizagp/inferzero) · [官网](https://rizagp.github.io/inferzero/) · 个人维护

**Intel 集成显卡上的本地 LLM C++ 推理引擎，兼容 OpenAI/Ollama API**

用 C++ 基于 Level Zero 从零编写的 Intel 集成显卡（Xe-LPG/Xe2/Xe3）本地 LLM 推理引擎，直接加载 GGUF 文件，提供 OpenAI、Anthropic、Ollama 兼容 API 与带网页搜索、语音对话的 Web UI。支持 MoE 专家从 SSD 流式读取、MTP/DFlash2 投机解码、schema 约束工具调用、长文档分块阅读与 PDF OCR。Windows 提供免编译安装包，Linux 提供 tar 包与 Dockerfile。需 Intel Core Ultra 集显或实验性支持 Arc 独显。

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
- MoE 模型专家从 SSD 流入 GPU 缓存，可运行超过显存的大模型
- MTP 与 DFlash2 投机解码，输出与普通解码逐字一致
- Web UI 含网页搜索、语音对话、音视频转写与 PDF OCR

## 适用场景

- 在无独显的 Intel 笔记本上本地运行 Qwen 系列 GGUF 模型
- 给 Pi 编码代理接入本地推理后端
- 通过浏览器或手机远程访问本地模型并语音对话
- 批量转写会议录音并生成摘要

## 场景标签

`推理引擎` `语音识别` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Fast local LLMs on an Intel laptop iGPU.** A from-scratch inference engine for **Intel integrated GPUs
> L5: C++ on **Level Zero**. It loads GGUF files directly, serves an **OpenAI-, Anthropic- and Ollama-compatible API with
> L6: a web UI** (web search and voice conversation included), and plugs into the Pi coding agent with

## 星数曲线

```mermaid
xychart-beta
    title "rizagp/inferzero 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 101 --> 230
    line [111, 113, 121, 126, 130, 134, 140, 143, 149, 153, 157, 162, 165, 169, 174, 176, 181, 185, 187, 191, 197, 199, 202, 205, 210, 220]
```

2026-12-01 111 → 2026-12-31 220（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `422376467969` · [字段定义](../../DATASET.md)*
