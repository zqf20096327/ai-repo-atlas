# rizagp/inferzero

⭐ 227 · C++ · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/rizagp/inferzero) · [官网](https://rizagp.github.io/inferzero/) · 个人维护

**Intel 核显/Arc 显卡上的本地 LLM 推理引擎**

用 C++ 基于 Level Zero 从零编写的推理引擎，面向 Core Ultra 核显（Meteor/Arrow/Lunar/Panther Lake）与 Arc A/B 系列显卡，直接加载 GGUF 文件，提供 OpenAI、Anthropic、Ollama 兼容 API 与带网页搜索、语音对话的 Web UI。机制上利用 iGPU 的 int8 DP4a 单元、MoE 专家从 SSD 流式读取、MTP/DFlash2 投机解码；每个模型与独立 f32 CPU 实现比对、输出确定性。仅支持 Intel GPU 与 Windows 11/Linux，无编译器和 Python 依赖。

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
- MoE 专家从 SSD 流入 GPU 缓存，可运行大于显存的模型
- MTP/DFlash2 投机解码，每步最多 7 token，输出与普通解码一致
- 每个模型对照独立 f32 CPU 实现校验，同提示逐位确定性

## 适用场景

- 在 Core Ultra 笔记本或 Arc 显卡上本地运行 GGUF 大模型
- 为编码 agent 提供本地模型推理后端
- 在 32GB 内存的笔记本上运行 35B 级 MoE 模型并处理长文档
- 通过 Web UI 做语音对话、会议转写与 PDF OCR

## 场景标签

`推理引擎` `语音识别` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Fast local LLMs on Intel GPUs.** A from-scratch inference engine for **the integrated graphics of Core Ultra lapto
> L5: C++ on **Level Zero**. It loads GGUF files directly, serves an **OpenAI-, Anthropic- and Ollama-compatible API with

## 星数曲线

```mermaid
xychart-beta
    title "rizagp/inferzero 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 111 --> 235
    line [121, 126, 130, 134, 140, 143, 149, 153, 157, 162, 165, 169, 174, 176, 181, 185, 187, 191, 197, 199, 202, 205, 210, 220, 225, 225]
```

2026-12-03 121 → 2027-01-02 225（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7357d313d717` · [字段定义](../../DATASET.md)*
