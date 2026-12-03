# prabanta-dev/janas

⭐ 757 · C · GPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/prabanta-dev/janas) · 个人维护

**纯 C 本地 LLM 推理工具集：超内存 MoE 模型跑在普通电脑上**

Janas 是一组用 C 编写、除 C 库外无其他依赖的 AI 工具：Janas-LLM 引擎在启动时测量机器的内存、CPU、GPU（Vulkan）与 Intel NPU，自适应选择运行方式，内存装不下的 MoE 模型从 NVMe SSD 流式读取专家；附带终端聊天 janas-chat、兼容 OpenAI/Ollama/Anthropic API 的 janas-server、模型下载器 janas-get、基准工具 janas-bench 及 MCP 服务，另有桌面应用 Brebus（本地文档检索聊天、 artifacts、听写）。提供 Linux/Windows/macOS 预编译包与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 大于内存的 MoE 模型可运行：专家从 NVMe SSD 流式读取并缓存
- 启动时测量内存/CPU/GPU/NPU 并自适应选择执行路径
- janas-server 提供 OpenAI、Ollama、Anthropic 三种兼容 HTTP API 与嵌入、语音转文本
- Brebus 桌面应用支持本地文档（PDF/Office/EPUB）检索问答与 Whisper 听写

## 适用场景

- 在 32 GB 内存的笔记本上运行 48 GB 的 Qwen3-Next-80B
- 为编辑器与本地程序提供 OpenAI 兼容的推理后端
- 通过 Brebus 在本机对 PDF、Word 等文档做检索问答
- 用 janas-bench 测量并分享本机推理性能报告

## 场景标签

`推理引擎` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L27: Janas is a family of tools for artificial intelligence, written in C with no dependencies beyond the C library, by 
> L33: Runs large language models, mixtures of experts above all, on whatever machine it finds, from a modest laptop to a 
> L54: The model behind an HTTP API that follows OpenAI's, Ollama's and Anthropic's (Claude Code), for editors and other p

## 星数曲线

```mermaid
xychart-beta
    title "prabanta-dev/janas 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 437 --> 786
    line [498, 545, 562, 466, 673, 690, 699, 707, 710, 712, 715, 726, 735, 734, 735, 736, 740, 747, 749, 750, 751, 753, 754, 756, 757, 757]
```

2026-10-31 498 → 2026-12-03 757（+259）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `52d08b24c187` · [字段定义](../../DATASET.md)*
