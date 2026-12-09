# prabanta-dev/janas

⭐ 762 · C · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/prabanta-dev/janas) · 个人维护

**纯 C 本地 LLM 推理引擎：让超内存 MoE 模型在笔记本上跑**

由 Maurizio Cammalleri 用 C 编写、无 C 库以外依赖的 AI 工具族，核心是 Janas-LLM 推理引擎：启动时测量内存、CPU、GPU（Vulkan）、Intel NPU 与 NVMe SSD，模型装得下就整体加载，装不下的 MoE 专家按 token 需求从 NVMe 流式读取。附带的工具包括终端聊天 janas-chat（MCP 工具、草稿）、遵循 OpenAI/Ollama/Anthropic 格式的 HTTP 服务器 janas-server、模型下载转换器 janas-get、基准工具 janas-bench、桌面应用 Brebus（Linux/Windows）以及文档检索等 MCP 服务。模型文件 .jns 发布于 Hugging Face；Linux/Windows/macOS 提供预编译包，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- MoE 模型大于内存时专家从 NVMe SSD 流式读取，配合专家缓存
- 自动探测并使用 CPU、Vulkan GPU、Intel NPU，测量结果下次启动复用
- janas-server 提供 OpenAI、Ollama、Anthropic 三种格式的 HTTP API 及代码补全、嵌入、语音转文字
- 提供 C、FreeBASIC、Node.js/TypeScript 的库接口与 MCP 服务器/客户端支持

## 适用场景

- 在 32 GB 内存的笔记本上本地运行超过内存的 Qwen3-Next-80B 等 MoE 模型
- 为编辑器和本地程序提供兼容 OpenAI/Ollama 格式的推理服务
- 通过 Brebus 或终端聊天在本机离线对话并检索本地文档
- 用 janas-bench 测量本机推理性能并生成可分享报告

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L27: Janas is a family of tools for artificial intelligence, written in C with no dependencies beyond the C library, by 
> L33: Runs large language models, mixtures of experts above all, on whatever machine it finds, from a modest laptop to a 
> L54: The model behind an HTTP API that follows OpenAI's, Ollama's and Anthropic's (Claude Code), for editors and other p

## 星数曲线

```mermaid
xychart-beta
    title "prabanta-dev/janas 星数(近 24 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09"]
    y-axis "stars" 683 --> 769
    line [690, 699, 707, 710, 712, 715, 726, 735, 734, 735, 736, 740, 747, 749, 750, 751, 753, 754, 756, 757, 759, 760, 761, 762]
```

2026-11-10 690 → 2026-12-09 762（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5b5fe77085cc` · [字段定义](../../DATASET.md)*
