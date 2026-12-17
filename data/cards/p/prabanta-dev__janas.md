# prabanta-dev/janas

⭐ 785 · C · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/prabanta-dev/janas) · 个人维护

**纯 C 本地 LLM 推理引擎家族：内存不够时从 NVMe 流式读取专家**

以 C 编写、除 C 标准库外无依赖的 AI 工具家族，面向在自己电脑上运行大语言模型的用户（笔记本到工作站）。核心 Janas-LLM 引擎在打开模型时测量内存、CPU、GPU（Vulkan）与 Intel NPU 并选择运行方式；混合专家模型超出内存时按 token 从 NVMe SSD 读取所需专家并缓存常用者。附终端聊天 janas-chat（MCP 工具、草稿）、兼容 OpenAI/Ollama/Anthropic API 的 janas-server、模型下载/转换工具及桌面应用 Brebus。官方提示仅在其测试过的硬件范围验证过，且缓存与全速读盘可能挤占系统内存。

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

- MoE 大于内存时专家流式读取，48 GB 模型在 32 GB 笔记本上运行
- 自动探测并使用 CPU、Vulkan GPU、Intel NPU 与 NVMe SSD
- HTTP API 兼容 OpenAI、Ollama 与 Anthropic 三种格式
- 提供 C/FreeBASIC/Node.js 库与 MCP 服务

## 适用场景

- 在没有足够 RAM 的笔记本上本地运行大型 MoE 模型
- 给编辑器或代码补全工具提供本地 OpenAI 兼容接口
- 在终端里聊天并让模型调用 MCP 工具

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L27: Janas is a family of tools for artificial intelligence, written in C with no dependencies beyond the C library, by 
> L33: Runs large language models, mixtures of experts above all, on whatever machine it finds, from a modest laptop to a 
> L54: The model behind an HTTP API that follows OpenAI's, Ollama's and Anthropic's (Claude Code), for editors and other p

## 星数曲线

```mermaid
xychart-beta
    title "prabanta-dev/janas 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 729 --> 790
    line [735, 734, 735, 736, 740, 747, 749, 750, 751, 753, 754, 756, 757, 759, 760, 761, 762, 764, 774, 780, 782, 783, 785]
```

2026-11-18 735 → 2026-12-17 785（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0428f1686815` · [字段定义](../../DATASET.md)*
