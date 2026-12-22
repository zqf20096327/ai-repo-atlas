# rizagp/inferzero

⭐ 191 · C++ · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/rizagp/inferzero) · [官网](https://rizagp.github.io/inferzero/) · 个人维护

**在 Intel 核显笔记本上本地运行 LLM 的 C++ 推理引擎**

基于 Level Zero 用 C++ 编写的推理引擎，面向 Intel 集成显卡（Xe-LPG/Xe2/Xe3）与实验性支持独立 Arc 卡；直接加载 GGUF 模型，提供兼容 OpenAI/Anthropic/Ollama 的 API 与带网页搜索、语音对话的 Web UI，并可通过一条命令接入 Pi 编码 agent。支持 MoE 专家从 SSD 流式加载、推测解码、会话缓存、PDF/图片 OCR 与多卡拆分推理。发布预编译包（Windows/Linux），无需编译器或 Python。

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

- 加载 GGUF 文件，提供 OpenAI/Anthropic/Ollama 兼容 API 与 Web UI
- MoE 专家从 SSD 流入 GPU 缓存，可运行超出显存的模型
- 推测解码（MTP/DFlash2）与确定性输出，附 f32 参考的精度校验
- 支持语音输入/输出、网页搜索、PDF OCR 与多 GPU 拆分

## 适用场景

- 在带 Arc 核显的 Intel 笔记本上本地运行大模型
- 为 Pi 编码 agent 提供本地推理后端
- 在 32GB 内存笔记本上运行超过显存容量的 MoE 模型
- 用 Web UI 进行带语音和网页搜索的对话及会议转录

## 场景标签

`推理引擎` `OCR` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: **Fast local LLMs on an Intel laptop iGPU.** A from-scratch inference engine for **Intel integrated GPUs
> L5: C++ on **Level Zero**. It loads GGUF files directly, serves an **OpenAI-, Anthropic- and Ollama-compatible API with

## 星数曲线

```mermaid
xychart-beta
    title "rizagp/inferzero 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 69 --> 202
    line [80, 87, 98, 99, 102, 104, 111, 113, 121, 126, 130, 134, 140, 143, 149, 153, 157, 162, 165, 169, 174, 176, 181, 185, 187, 191]
```

2026-11-23 80 → 2026-12-22 191（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4290cdc931c1` · [字段定义](../../DATASET.md)*
