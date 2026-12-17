# rizagp/inferzero

⭐ 174 · C++ · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/rizagp/inferzero) · [官网](https://rizagp.github.io/inferzero/) · 个人维护

**在 Intel 核显上本地运行 LLM 的 C++ 推理引擎**

用 C++ 基于 Level Zero 从零编写的推理引擎，面向 Intel 集成显卡（Xe-LPG/Xe2/Xe3）及 Arc 独显。直接读取 GGUF 文件，提供兼容 OpenAI、Anthropic、Ollama 的 API 与 Web UI（含网页搜索、语音对话、PDF/图像 OCR、长文档读取），一条命令接入 Pi 编码代理。通过 int8 DP4a、MoE 专家从 SSD 流式加载、投机解码（MTP/DFlash2）等机制运行，并与 llama.cpp 的速度和困惑度对照。Windows 提供打包发布，Linux 提供压缩包、Docker 与 compose 文件。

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
- MoE 专家从 SSD 流式加载，可运行超过 GPU 显存的模型
- MTP 与 DFlash2 投机解码，输出与普通解码一致
- 每个模型对照独立 f32 CPU 实现校验精度并测量困惑度

## 适用场景

- 在没有独显的 Intel Core Ultra 笔记本上本地运行大模型
- 为编码代理接入本地 LLM 服务
- 通过 Web UI 进行带网页搜索和语音的对话
- 转写并总结音视频会议录音文件

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **Fast local LLMs on an Intel laptop iGPU.** A from-scratch inference engine for **Intel integrated GPUs
> L5: C++ on **Level Zero**. It loads GGUF files directly, serves an **OpenAI-, Anthropic- and Ollama-compatible API with
> L16: - **Prompts 2.7-7.4x faster than llama.cpp** (Vulkan / SYCL) on the same GGUF files and laptop, by building every

## 星数曲线

```mermaid
xychart-beta
    title "rizagp/inferzero 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 23 --> 187
    line [36, 53, 58, 65, 76, 80, 87, 98, 99, 102, 104, 111, 113, 121, 126, 130, 134, 140, 143, 149, 153, 157, 162, 165, 169, 174]
```

2026-11-18 36 → 2026-12-17 174（+138）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3746b72a5add` · [字段定义](../../DATASET.md)*
