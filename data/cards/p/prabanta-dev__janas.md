# prabanta-dev/janas

⭐ 785 · C · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/prabanta-dev/janas) · 个人维护

**纯 C 的本地 LLM 推理引擎：让超出内存的大模型在笔记本上运行**

Janas 是以 C 编写、除 C 库外无依赖的 AI 工具族，核心是 Janas-LLM 推理引擎：启动时测量机器的内存、CPU、GPU（Vulkan）、Intel NPU 并选择运行方式；混合专家模型超出内存时从 NVMe SSD 流式读取专家。附带终端聊天 janas-chat、兼容 OpenAI/Ollama/Anthropic API 的 janas-server、模型下载与转换工具 janas-get，以及桌面应用 Brebus（文档检索、MCP 服务、Python 沙箱）。提供 Linux/Windows/macOS 预编译包，也可源码构建；项目处于早期阶段，版本每周多次更新。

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

- 超过内存的 MoE 模型可运行：专家按需从 NVMe SSD 读取并缓存
- 自动测量 CPU/GPU/NPU 并选择执行路径，结果跨次启动保留
- janas-server 提供 OpenAI、Ollama、Anthropic 格式的 HTTP API 与代码补全
- 附带 MCP 服务（文档/文件/网页/天气等）及 C/FreeBASIC/Node.js 库

## 适用场景

- 在 32 GB 笔记本上运行 48 GB 的混合专家模型
- 为编辑器与其他程序提供本地 OpenAI 兼容 API
- 通过 Brebus 在本地窗口内管理模型、聊天并检索自己的文档
- 用 janas-bench 测量本机并分享性能报告

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L31: ### Janas-LLM, the engine
> L54: The model behind an HTTP API that follows OpenAI's, Ollama's and Anthropic's (Claude Code), for editors and other p

## 星数曲线

```mermaid
xychart-beta
    title "prabanta-dev/janas 星数(近 24 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 721 --> 788
    line [726, 735, 734, 735, 736, 740, 747, 749, 750, 751, 753, 754, 756, 757, 759, 760, 761, 762, 764, 774, 780, 782, 783, 783]
```

2026-11-17 726 → 2026-12-16 783（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `04090fb6400b` · [字段定义](../../DATASET.md)*
