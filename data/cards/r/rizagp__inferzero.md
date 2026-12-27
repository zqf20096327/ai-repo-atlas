# rizagp/inferzero

⭐ 210 · C++ · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/rizagp/inferzero) · [官网](https://rizagp.github.io/inferzero/) · 个人维护

**Intel 核显上的本地 LLM 推理引擎，兼容多家 API**

面向 Intel 集成 GPU（Xe-LPG/Xe2/Xe3 及部分独立 Arc 卡）的 C++ 推理引擎，基于 Level Zero 编写，直接读取 GGUF 文件。提供兼容 OpenAI、Anthropic 与 Ollama 的 API 及 Web UI（含网页搜索、语音对话、PDF OCR、长文档分块阅读），并可一键接入 Pi 编码 agent。支持 MoE 专家流式加载、投机解码、会话缓存与多卡模型切分。需 Windows 11 或较新 Ubuntu、Intel 图形驱动与核显，预编译包无需编译器与 Python。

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
- MoE 模型专家可从 SSD 流式载入 GPU 缓存，运行超显存模型
- 基于 MTP 与 DFlash2 的投机解码，输出与普通解码一致
- Web UI 含网页搜索、语音对话、转写与 PDF OCR（Xiaomi-OCR-0）

## 适用场景

- 在 Intel Core Ultra 核显笔记本上本地运行大模型
- 通过兼容 API 给编码 agent 或本地工具接入模型
- 在 32 GB 内存笔记本上运行超过显存容量的 MoE 模型
- 从手机远程访问本地模型服务并语音对话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Fast local LLMs on an Intel laptop iGPU.** A from-scratch inference engine for **Intel integrated GPUs
> L5: C++ on **Level Zero**. It loads GGUF files directly, serves an **OpenAI-, Anthropic- and Ollama-compatible API with
> L7: one command. Built and tuned on a Core Ultra 5 125H with 32 GB of RAM: no discrete GPU, no XMX matrix engines.

## 星数曲线

```mermaid
xychart-beta
    title "rizagp/inferzero 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 92 --> 215
    line [102, 104, 111, 113, 121, 126, 130, 134, 140, 143, 149, 153, 157, 162, 165, 169, 174, 176, 181, 185, 187, 191, 197, 199, 202, 205]
```

2026-11-28 102 → 2026-12-27 205（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `23377c176b7c` · [字段定义](../../DATASET.md)*
