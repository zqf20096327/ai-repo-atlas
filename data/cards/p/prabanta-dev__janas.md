# prabanta-dev/janas

⭐ 761 · C · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/prabanta-dev/janas) · 个人维护

**纯 C 本地 LLM 推理引擎：让大于内存的 MoE 模型在个人电脑上运行**

用 C 编写、仅依赖 C 库的 AI 工具族：核心引擎 Janas-LLM 在启动模型时测量机器的内存、CPU、GPU（Vulkan）与 Intel NPU，模型放得下就整体加载，放不下的 MoE 专家从 NVMe SSD 流式读取。附带的工具有终端聊天 janas-chat、兼容 OpenAI/Ollama/Anthropic API 的 janas-server、模型下载与转换的 janas-get、基准测试 janas-bench，以及桌面应用 Brebus（本地模型目录、带文档检索的聊天、语音听写）。提供 Linux/Windows/macOS 预编译包，也可源码构建。作者说明开发机之外硬件覆盖有限，部分 GPU 驱动问题仍开放。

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

- 大于 RAM 的 MoE 模型可运行：专家按需从 NVMe 读取并缓存
- 自动测量内存/CPU/GPU/NPU 并选择运行方式，结果跨启动保留
- janas-server 提供 OpenAI、Ollama、Anthropic 三种兼容 API 与嵌入、语音转文字、代码补全
- 提供 C/FreeBASIC/Node.js 库及多个 MCP 服务

## 适用场景

- 在 32 GB 内存的笔记本上运行 48 GB 量级的 Qwen MoE 模型
- 为编辑器与其他程序提供本地 OpenAI/Ollama/Anthropic 兼容接口
- 通过 janas-bench 汇报本机推理性能
- 用 Brebus 在本地窗口内管理模型并与自有文档聊天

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
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 437 --> 790
    line [466, 673, 690, 699, 707, 710, 712, 715, 726, 735, 734, 735, 736, 740, 747, 749, 750, 751, 753, 754, 756, 757, 759, 760, 761, 761]
```

2026-11-07 466 → 2026-12-07 761（+295）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d8794490bbdc` · [字段定义](../../DATASET.md)*
