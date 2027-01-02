# cluaiz/cluaiz

⭐ 37 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/cluaiz/cluaiz) · [官网](https://cluaiz.com) · 组织维护

**本地 AI 推理引擎：聊天/语音/视觉/Agent 一体化 API**

以 Rust 编写的推理引擎，将 GGUF 模型推理、语音合成与转写、视觉、嵌入与向量检索、Agent 与 MCP 工具整合在同一进程与一个 OpenAI 兼容 API 下。加载前测量可用 GPU 内存与 RAM 并规划模型分层放置，支持 MoE 专家从 SSD 流式读取。附带桌面 App、`cluaiz agent` 编码代理与工具权限审批、审计日志机制。底层推理使用 llama.cpp 与 ONNX Runtime；提供 Windows/macOS/Linux 安装脚本。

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

- 单进程提供聊天、视觉、语音、转写与嵌入，共用一个 OpenAI 兼容 API
- 加载前测量 GPU 内存与 RAM 并自动规划模型放置（GPU 层/KV cache）
- MoE 模型超过 VRAM+RAM 时从 SSD 流式读取专家
- Agent 沙箱默认模式、操作审批与审计日志

## 适用场景

- 在小内存机器上加载超出 VRAM+RAM 的大模型推理
- 为应用提供本地 OpenAI 兼容 API 并接入 MCP 工具
- 在文件夹内运行编码代理读写文件与执行命令
- 本地构建带语音与文档检索的应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: Models that think, see, listen, speak and remember, behind one OpenAI-compatible API, on your machine
> L49: - **One engine for chat, voice, vision and embeddings.** Chat, vision, speech, transcription and embeddings share o
> L51: - **Works with what you already use.** Any OpenAI client can point at Cluaiz, and MCP clients such as Claude
> L69: |**Your existing apps**|OpenAI-compatible routes, plus CEP (JSON-RPC 2.0) over HTTP, MCP or a C library for everyth

## 星数曲线

```mermaid
xychart-beta
    title "cluaiz/cluaiz 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-28", "2027-01-02"]
    y-axis "stars" 34 --> 39
    line [35, 36, 37, 38, 37, 37]
```

2026-12-04 35 → 2027-01-02 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `332b5afcac42` · [字段定义](../../DATASET.md)*
