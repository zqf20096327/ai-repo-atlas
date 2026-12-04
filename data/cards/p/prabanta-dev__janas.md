# prabanta-dev/janas

⭐ 759 · C · GPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/prabanta-dev/janas) · 个人维护

**纯 C 本地 LLM 推理引擎家族：内存装不下的 MoE 从 NVMe 流式运行**

由 Maurizio Cammalleri 用纯 C 编写的 AI 工具家族，仅依赖 C 库。核心引擎 Janas-LLM 打开模型时测量机器的内存、CPU、GPU（Vulkan）、Intel NPU 与 NVMe SSD，模型装得下则整体加载，装不下（MoE 大于 RAM）则按 token 从 SSD 读取所需专家并缓存常用者。配套终端聊天 janas-chat、兼容 OpenAI/Ollama/Anthropic API 的 janas-server、模型下载工具 janas-get、基准工具 janas-bench、桌面应用 Brebus 与一组 MCP 服务。提供 Linux/Windows/macOS 预编译包，也可从源码构建。README 自述目前支持的硬件范围有限，新版本每周发布多次。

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

- 大于内存的 MoE 模型可运行：所需专家从 NVMe SSD 流式读取并缓存
- 自动测量本机内存/CPU/GPU/NPU 并选择运行方式，测量结果下次启动保留
- janas-server 提供 OpenAI、Ollama、Anthropic 兼容 HTTP API、代码补全与嵌入
- C/FreeBASIC/Node.js 库接口，MCP 服务与 janas-mcp 工具

## 适用场景

- 在 32 GB 笔记本上运行 48 GB 的 Qwen3-Next-80B 类 MoE 模型
- 给编辑器或其他程序提供本地 OpenAI 兼容推理服务
- 终端内与本地模型对话并接入 MCP 工具

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L27: Janas is a family of tools for artificial intelligence, written in C with no dependencies beyond the C library, by 
> L31: ### Janas-LLM, the engine
> L33: Runs large language models, mixtures of experts above all, on whatever machine it finds, from a modest laptop to a 

## 星数曲线

```mermaid
xychart-beta
    title "prabanta-dev/janas 星数(近 25 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04"]
    y-axis "stars" 437 --> 788
    line [545, 562, 466, 673, 690, 699, 707, 710, 712, 715, 726, 735, 734, 735, 736, 740, 747, 749, 750, 751, 753, 754, 756, 757, 759]
```

2026-11-01 545 → 2026-12-04 759（+214）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `26e1636070a6` · [字段定义](../../DATASET.md)*
