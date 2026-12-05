# rizagp/inferzero

⭐ 130 · C++ · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/rizagp/inferzero) · [官网](https://rizagp.github.io/inferzero/) · 个人维护 · 中文 README

**在 Intel 核显笔记本上运行本地 LLM 的推理引擎**

用 C++ 基于 Level Zero 从零编写的推理引擎，面向 Intel 集成 GPU（Xe-LPG/Xe2/Xe3），直接加载 GGUF 模型文件，提供兼容 OpenAI、Anthropic 与 Ollama 的 API 及带网页搜索与语音对话的 Web UI，可一条命令接入 Pi 编码 agent。通过 DP4a 单元构建矩阵运算、从 SSD 流式读取 MoE 专家权重、支持投机解码；所有模型对照独立 f32 CPU 实现校验精度，并公布困惑度与延迟对比数据。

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

- 加载 GGUF（IQ1-IQ4、Q2_K-Q8_0、MXFP4、NVFP4 等量化类型）
- 提供 OpenAI/Anthropic/Ollama 兼容 API 与 Web UI（搜索、语音对话、转录）
- MoE 专家权重从 SSD 流式读取，支持大于显存的模型
- 投机解码（MTP 块 + DFlash2 drafter）并给出确定性输出保证

## 适用场景

- 在无独立显卡的 Intel Core Ultra 笔记本上本地运行 LLM
- 为 Pi 编码 agent 提供本地模型后端
- 通过 Web UI 在浏览器或手机上进行网页搜索问答与语音对话
- 在 Arc B580/A770 等独立显卡上做实验性推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: **Fast local LLMs on an Intel laptop iGPU.** A from-scratch inference engine for **Intel integrated GPUs
> L8: C++ on **Level Zero**. It loads GGUF files directly, serves an **OpenAI-, Anthropic- and Ollama-compatible API with
> L30: - **Built for agents and long documents**: prompt and session caches (a new message only processes itself), system

## 星数曲线

```mermaid
xychart-beta
    title "rizagp/inferzero 星数(近 23 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 142
    line [6, 11, 13, 14, 15, 16, 23, 36, 53, 58, 65, 76, 80, 87, 98, 99, 102, 104, 111, 113, 121, 126, 130]
```

2026-11-10 6 → 2026-12-05 130（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `5993af708393` · [字段定义](../../DATASET.md)*
