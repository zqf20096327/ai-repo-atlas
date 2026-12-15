# cluaiz/cluaiz

⭐ 38 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/cluaiz/cluaiz) · [官网](https://cluaiz.com) · 组织维护

**本地 AI 推理引擎：多模态模型、agent 与统一 API 单进程运行**

用 Rust 编写的推理引擎：GGUF 模型经 llama.cpp 运行，语音与视觉模型经 ONNX Runtime 运行，聊天、视觉、语音、转录与嵌入共享同一进程、模型库与 OpenAI 兼容 API。加载前测量空闲 GPU 内存与 RAM 自动决定层放置与上下文，支持超过显存+内存的 MoE 模型从磁盘流式读取。提供 agent（读写文件、执行命令前询问）、工具/MCP 接入、经确认的项目记忆与审计日志。提供 Windows/macOS/Linux 安装脚本与桌面 App。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聊天、视觉、语音、转录与嵌入共用一个进程与一个 API
- 每次加载前测量 GPU/RAM 自动放置模型层，MoE 专家可从 SSD 流式读取
- OpenAI 兼容 API，MCP 客户端可经 cluaiz mcp-server 接入
- agent 默认沙箱运行、写操作前询问并记录审计日志

## 适用场景

- 在一台机器上同时跑聊天、语音与嵌入而不部署多个服务
- 让 agent 在指定文件夹内读写文件并执行命令
- 在显存有限的 GPU 上运行超过显存+内存容量的 MoE 模型
- 把现有 OpenAI 客户端指向本地引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: The AI engine where models, voice, vision, memory, tools, agents and workflows work as one, under your control, in e
> L20: Models that think, see, listen, speak and remember, behind one OpenAI-compatible API, on your machine
> L132: Under the hood, GGUF models run on llama.cpp and speech and vision models on

## 星数曲线

```mermaid
xychart-beta
    title "cluaiz/cluaiz 星数(近 14 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-15"]
    y-axis "stars" 27 --> 39
    line [28, 29, 30, 31, 32, 33, 34, 33, 34, 35, 36, 37, 38, 38]
```

2026-11-16 28 → 2026-12-15 38（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `efde1a9eb979` · [字段定义](../../DATASET.md)*
