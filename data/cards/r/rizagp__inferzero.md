# rizagp/inferzero

⭐ 205 · C++ · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/rizagp/inferzero) · [官网](https://rizagp.github.io/inferzero/) · 个人维护

**为 Intel 集成显卡提供本地 LLM 推理引擎与兼容 API 服务**

用 C++ 基于 Level Zero 从零编写的推理引擎，面向 Intel 核显（Xe-LPG/Xe2/Xe3）及实验性的独立 Arc 卡。直接加载 GGUF 文件，提供 OpenAI/Anthropic/Ollama 兼容 API 与含网页搜索、语音对话的 web UI，可一条命令接入 Pi 编码 agent。机制上使用 int8 DP4a 矩阵运算、MoE 专家从 SSD 流式读取、投机解码与确定性输出；依赖 Intel 显卡驱动，Windows 提供免编译安装包，Linux 需 Intel GPU runtime。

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

- 加载 GGUF 文件，提供 OpenAI/Anthropic/Ollama 兼容 API 与 web UI
- MoE 专家从 SSD 流式读入 GPU 缓存，可运行大于显存的模型
- 投机解码（MTP 与 DFlash2 起草器，每步最多 7 token）
- 语音对话、PDF/图片 OCR、长文档分段阅读与网页搜索

## 适用场景

- 在 Intel Core Ultra 笔记本核显上本地运行大模型
- 为本地模型提供 OpenAI 兼容 API 接入编码 agent
- 在 32GB 内存笔记本上运行超出显存的 MoE 模型
- 通过 web UI 进行语音对话与长文档问答

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Fast local LLMs on an Intel laptop iGPU.** A from-scratch inference engine for **Intel integrated GPUs
> L5: C++ on **Level Zero**. It loads GGUF files directly, serves an **OpenAI-, Anthropic- and Ollama-compatible API with
> L7: one command. Built and tuned on a Core Ultra 5 125H with 32 GB of RAM: no discrete GPU, no XMX matrix engines.

## 星数曲线

```mermaid
xychart-beta
    title "rizagp/inferzero 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 89 --> 212
    line [99, 102, 104, 111, 113, 121, 126, 130, 134, 140, 143, 149, 153, 157, 162, 165, 169, 174, 176, 181, 185, 187, 191, 197, 199, 202]
```

2026-11-27 99 → 2026-12-26 202（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `addd1af2c8ba` · [字段定义](../../DATASET.md)*
