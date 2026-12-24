# rizagp/inferzero

⭐ 199 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/rizagp/inferzero) · [官网](https://rizagp.github.io/inferzero/) · 个人维护

**在 Intel 集成显卡上本地运行 LLM 的推理引擎**

用 C++ 基于 Level Zero 编写的面向 Intel 集成 GPU（Xe-LPG/Xe2/Xe3）的 LLM 推理引擎，直接读取 GGUF 文件，提供兼容 OpenAI、Anthropic 和 Ollama 的 API 及 Web UI（含联网搜索与语音对话）。支持 MoE 专家流式加载使模型超出显存运行、投机解码、确定性输出、PDF/图像 OCR、会话缓存等机制。提供 Windows/Linux 预编译包，无需编译器与 Python；离散 Arc 显卡为实验性支持。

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

- 读取 GGUF 文件，提供 OpenAI/Anthropic/Ollama 兼容 API 与 Web UI
- MoE 专家从 SSD 流式读入 GPU 缓存，可运行超出显存的模型
- 投机解码（MTP 与 DFlash2 起草器，每步最多 7 token）
- 语音对话、转写菜单与基于 Xiaomi-OCR-0 的 PDF/图像 OCR

## 适用场景

- 在没有独立显卡的 Intel Core Ultra 笔记本上本地运行大模型
- 为编码 agent（如 Pi）提供本地推理后端
- 通过 Web UI 进行带联网搜索与语音的本地对话
- 转写并总结会议、录音与音视频文件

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `36d9ef847df3` · [字段定义](../../DATASET.md)*
