# rizagp/inferzero

⭐ 176 · C++ · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/rizagp/inferzero) · [官网](https://rizagp.github.io/inferzero/) · 个人维护

**Intel 核显本地运行 LLM 的 C++ 推理引擎**

用 C++ 基于 Level Zero 从零编写的推理引擎，面向 Intel 集成 GPU（Xe-LPG/Xe2/Xe3）与实验性支持独立 Arc 显卡，直接读取 GGUF 文件，提供 OpenAI/Anthropic/Ollama 兼容 API 与带网页搜索、语音对话的 Web UI。包含推测解码、MoE 专家从 SSD 流式加载、会话缓存、PDF/图像 OCR、语音转写等功能。Windows 提供压缩包免编译运行，Linux 提供 tar 包与 Dockerfile；需 Intel 显卡驱动与 Core Ultra/Arc 硬件。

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

- 直接加载 GGUF 文件，提供 OpenAI/Anthropic/Ollama 兼容 API
- 支持 MoE 专家从 SSD 流式加载，可运行超过显存的模型
- 推测解码（MTP/DFlash2）不改写输出文本
- Web UI 含网页搜索、语音对话、PDF OCR 与会议转写

## 适用场景

- 在没有独立显卡的 Intel Core Ultra 笔记本上本地运行大模型
- 为 Pi 编码代理等工具提供本地 OpenAI 兼容 API
- 用本地模型处理长文档阅读、PDF OCR 与音视频转写
- 在多张 Arc 显卡间拆分运行一个大模型

## 场景标签

`推理引擎` `语音识别` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Fast local LLMs on an Intel laptop iGPU.** A from-scratch inference engine for **Intel integrated GPUs
> L5: C++ on **Level Zero**. It loads GGUF files directly, serves an **OpenAI-, Anthropic- and Ollama-compatible API with
> L61: GPU runtime and nothing else (bash, curl): docs/install.md. A `Dockerfile`, a

## 星数曲线

```mermaid
xychart-beta
    title "rizagp/inferzero 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 41 --> 188
    line [53, 58, 65, 76, 80, 87, 98, 99, 102, 104, 111, 113, 121, 126, 130, 134, 140, 143, 149, 153, 157, 162, 165, 169, 174, 176]
```

2026-11-19 53 → 2026-12-18 176（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `70bcbed9d599` · [字段定义](../../DATASET.md)*
