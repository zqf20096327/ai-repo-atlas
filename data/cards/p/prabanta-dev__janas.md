# prabanta-dev/janas

⭐ 764 · C · GPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/prabanta-dev/janas) · 个人维护

**纯 C 本地 LLM 推理引擎：RAM 装不下的 MoE 模型从 NVMe 流式运行**

Janas 是一组用 C 编写、除 C 标准库外无依赖的 AI 工具族，作者 Maurizio Cammalleri。核心引擎 Janas-LLM 在本地机器（CPU、Vulkan GPU、Intel NPU、NVMe SSD）上运行语言模型，重点支持混合专家模型：模型大于内存时按 token 从磁盘流式读取专家，并自动测量硬件选择运行方式。附带终端聊天 janas-chat、兼容 OpenAI/Ollama/Anthropic API 的 janas-server、模型下载器 janas-get、基准工具 janas-bench、MCP 服务与桌面应用 Brebus。提供 Linux/Windows/macOS 预编译包，源码可编译；README 自述处于早期阶段（Young），仅在有限硬件上测试过。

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

- MoE 专家从 NVMe 流式读取，模型可大于内存（Qwen3-Next-80B 于 32 GB 内存机器运行）
- 自动测量 CPU/GPU/NPU 并选择运行方式，测量结果缓存供下次启动使用
- janas-server 提供兼容 OpenAI、Ollama、Anthropic 的 HTTP API
- 提供 C、FreeBASIC、Node.js 库接口及多类 MCP 服务

## 适用场景

- 在没有大内存的笔记本上本地运行超 RAM 的大模型
- 给编辑器或其他程序提供本地 OpenAI 兼容 API 后端
- 通过 MCP 给聊天客户端接入文档、文件、网页等本地服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L27: Janas is a family of tools for artificial intelligence, written in C with no dependencies beyond the C library, by 
> L31: ### Janas-LLM, the engine
> L54: The model behind an HTTP API that follows OpenAI's, Ollama's and Anthropic's (Claude Code), for editors and other p

## 星数曲线

```mermaid
xychart-beta
    title "prabanta-dev/janas 星数(近 24 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 702 --> 769
    line [707, 710, 712, 715, 726, 735, 734, 735, 736, 740, 747, 749, 750, 751, 753, 754, 756, 757, 759, 760, 761, 762, 764, 764]
```

2026-11-12 707 → 2026-12-11 764（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `4d7e84ff7173` · [字段定义](../../DATASET.md)*
