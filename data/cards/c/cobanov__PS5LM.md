# cobanov/PS5LM

⭐ 900 · Python · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/cobanov/PS5LM) · [官网](https://ps5lm.cobanov.dev) · 个人维护

**破解版 PS5 上的 llama.cpp 模型服务器：电视上跑 GGUF 模型并供全屋调用**

面向已破解 PS5 的本地模型服务器应用：以 llama.cpp Vulkan 后端在主机 RDNA 2 GPU 上加载 GGUF 模型，通过 OpenAI、Anthropic 与 TypeSafe 风格 API 服务局域网设备，并在电视界面展示流式请求、温度功耗监控与模型管理。规划器按可用内存自动选取上下文长度与缓存配置，应用从 Hugging Face 自行下载模型。要求固件 7.00–13.60 且加载 kstuff-lite、etaHEN 等 payload；多主机 fleet 切分推理为实验性且 RPC 无鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama.cpp Vulkan 后端运行于 PS5 GPU，支持其全部架构与量化格式
- 提供 OpenAI /v1/chat/completions、Anthropic /v1/messages 及 /v1/systemone 决策 API
- 内置规划器按空闲内存为 GGUF 选取最长上下文与缓存配置
- 实验性 fleet 可将一个 GGUF 经 RPC 切分到多台 PS5 与 PC GPU/CPU

## 适用场景

- 把破解 PS5 变成家庭局域网内的私有模型服务器
- 让笔记本、手机或 Codex/Claude Code 等编码工具连接主机上的模型
- 在电视上直观查看模型生成过程与主机温度功耗负载
- 单机内存不够时用多台主机加 PC 混合切分跑大模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6:  llama.cpp on the console's GPU, with OpenAI and Anthropic APIs and a screen made for the TV.
> L17: PS5LM is for anyone with a jailbroken PS5 who wants a private model server at home. It loads a GGUF
> L34: - **It runs on the GPU.** llama.cpp's Vulkan backend on the console's RDNA 2 GPU, with 11.4 GB of the

## 星数曲线

```mermaid
xychart-beta
    title "cobanov/PS5LM 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 663 --> 921
    line [684, 817, 830, 832, 840, 844, 845, 849, 852, 855, 857, 859, 862, 870, 873, 874, 880, 881, 883, 887, 890, 891, 892, 896, 900]
```

2026-11-07 684 → 2026-12-07 900（+216）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2e2c5689626a` · [字段定义](../../DATASET.md)*
