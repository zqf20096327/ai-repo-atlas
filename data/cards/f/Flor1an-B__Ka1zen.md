# Flor1an-B/Ka1zen

⭐ 13 · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/Flor1an-B/Ka1zen) · [官网](https://github.com/Flor1an-B/Ka1zen/releases/latest) · 个人维护

**在 Apple Silicon Mac 上完全离线运行开源 LLM 的原生聊天应用**

Ka1zen 是一款原生 macOS 应用，通过 Apple MLX 框架在本地运行开源大语言模型，无账号、无云端、无遥测。功能包括本地聊天、双引擎（MLX + GGUF/llama.cpp）、视觉输入、思考模式、网页搜索与引用、图像生成与编辑、基于 Apple NLEmbedding 的 PDF/文本 RAG 索引、逐 token logprobs 检查器、语音输入与 TTS，以及面向 Continue/Cursor/Zed 等工具的 OpenAI 兼容 API 代理。要求 macOS 15+、Apple Silicon、16 GB 起内存；需从 python.org 安装 Python 3.14 并运行 install.sh。应用本体为 PolyForm Noncommercial 许可，不公开源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双引擎：MLX 为主，GGUF 经 llama.cpp 的 llama-server 运行
- Fast Mode 投机解码（含 MoE 的 MTP）与 RAG 本地嵌入索引
- 本地图像生成/编辑（FLUX.2-klein-9B、Qwen-Image、Z-Image 经 mflux）
- OpenAI 兼容 API Relay，可混合本地与云端模型

## 适用场景

- 在 Mac 上离线处理医疗笔记、NDA 代码等隐私内容
- 无需 API key 零成本试用 Qwen/Gemma/DeepSeek/Mistral/Llama 等开源模型
- 为本地 PDF/代码建 RAG 问答索引
- 把本地模型接入 Continue/Cursor/Zed 等编辑器

## 场景标签

`图像生成` `语音合成` `RAG` · 领域:内容生成

## 证据(README 行号)

> L22:  Ka1zen — a native macOS chat with images, web search, thinking mode and image generation.
> L26: Ka1zen is a native macOS app that runs open large-language models **locally** on your Mac via Apple's **MLX** frame
> L60: |🔒 **100 % offline**|Nothing leaves your Mac unless you explicitly configure a cloud endpoint|

## 星数曲线

```mermaid
xychart-beta
    title "Flor1an-B/Ka1zen 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d4077b1af5e2` · [字段定义](../../DATASET.md)*
